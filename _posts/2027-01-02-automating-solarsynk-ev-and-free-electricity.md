---
layout: post
title: "Automating SolarSynk with Home Assistant: EVs, Free Electricity, and Smart Export"
date: 2027-01-02
excerpt: How I use Home Assistant and the SolarSynk app to charge cheaply overnight, react to EV and free electricity sessions, and export only yesterday's surplus solar.
categories: [home-assistant]
tags: [home-assistant, solarsynk, solar, battery, ev, automation, edf]
---

Managing a home battery manually gets old quickly once you start juggling overnight tariffs, an EV charger, and ad-hoc free electricity sessions. I put together a pair of Home Assistant automations (backed by a couple of helpers and template sensors) that handle the entire cycle automatically, talking directly to my inverter through my **[SolarSynk (solarsynkv2)](https://github.com/BlythMeister/solarsynkv2)** Home Assistant app.

## Why limit exports to yesterday's solar?

If you have a cheap overnight tariff and a **Smart Export Guarantee (SEG)** export rate, it's tempting to just dump the whole battery back to the grid every night and refill it cheaply. However, most SEG tariffs explicitly forbid exporting grid-imported ("brown") electricity—they are meant for genuine renewable ("green") generation from your solar panels.

By tracking how much solar energy I actually generated and didn't already export during the day, I ensure the inverter only ever discharges that *green* surplus back to the grid. Anything imported overnight stays in the battery for home use, keeping everything strictly within the spirit and terms of the SEG.

## What the setup does

The goal is straightforward:

- Charge the battery to **100%** overnight during **23:00-00:00** and **02:00-06:00** on normal nights.
- On nights when there is surplus solar to export (**> 0.5 kWh**):
  - During **23:00-00:00** (Slot 6), if the battery already has enough charge to export the full surplus above the **20% SOC** floor, hold it at its current SOC and import house load from the grid rather than topping up only to export it again. If it's short, top it up *just enough* to hit `20% + surplus%`.
  - Between **00:00 and 02:00** (Slot 1), discharge that surplus down to the target SOC (never dipping below the **20% SOC** floor).
  - From **02:00-06:00** (Slot 2), recharge back to **100%** for the next day.
- Snapshot what was *actually* dumped overnight at **04:00** so that overnight export never counts against the next day's solar generation.
- Hold off exporting completely if the EV is plugged in, a free electricity session is active, or the surplus is **0.5 kWh or less**.
- During free electricity sessions, charge across every time slot to **100%**.

## The integrations behind it

To know when a free electricity session is running and whether the car is plugged in, I rely on two community Home Assistant integrations (neither are mine, both work well):

- **[HomeAssistant-EDFEnergy](https://github.com/stevekirtley/HomeAssistant-EDFEnergy)** by Steve Kirtley, which brings my EDF Energy account data into Home Assistant, including a calendar entity for upcoming and active Free Electricity sessions.
- **[pod-point-home-assistant-component](https://github.com/NikNakk/pod-point-home-assistant-component)** by NikNakk, which integrates my Pod Point EV charger and exposes a binary sensor for whether the cable is plugged in.

## How the SolarSynk app runs and manages settings

My **[solarsynkv2](https://github.com/BlythMeister/solarsynkv2)** app acts as the bridge between Home Assistant and the inverter's 6 programmable time-of-use slots (`sellTime1` through `sellTime6`). It exposes live sensors for each slot's start time, target capacity, charge enable flag, and sell enable flag, alongside battery SOC and daily PV/export totals.

To write changes back to the inverter, the app watches a helper entity (`input_text.solarsynk_inverter_settings`). Whenever a JSON payload is written to that helper, the app picks it up, pushes those settings to the inverter, clears the text helper back to an empty string (`''`), and immediately refreshes the sensors after a 5-second delay so Home Assistant stays in sync.

Because pushing too many parameters in one go can be unreliable, the automation chunks updates into **batches of up to 6 keys** and waits for the helper to clear (with a 2-minute timeout) before sending the next batch.

## Separating overnight dumps from daytime solar

A common trap with daily `export` counters is that they include energy exported during an overnight battery dump as well as excess solar exported during the afternoon. To keep the accounting accurate, I track two `input_number` helpers:

- **`input_number.solarsynk_green_dumped_overnight`** — Snapshotted at **04:00** (once the `00:00-02:00` dump has finished) to record the actual kWh exported overnight.
- **`input_number.solarsynk_green_max_potential_dump`** — Reset to `0` at **04:00**, then ratcheted upward through the day using `day_pv_energy - today_solar_exported`.

Three small **Template Sensors** keep the math in one single place for both the automations and the dashboard:

- **`sensor.solarsynk_today_solar_exported`**: `max(0, total_export - dumped_overnight)`
- **`sensor.solarsynk_target_soc_tonight`**: Converts `max_potential_dump` into a floored whole percentage (`| int`) of the **10.64 kWh** battery so it never rounds *up* past the actual solar surplus. Clamps at the **20% SOC** floor and returns **`100%`** whenever `max_potential <= 0.5 kWh` or no export would take place.
- **`sensor.solarsynk_estimated_export_tonight`**: Derived directly from `sensor.solarsynk_target_soc_tonight` so the estimated kWh on the dashboard always matches what the inverter is actually targeting.

## The two automations

### 1. Track Green Max Potential Dump

- At **04:00**, snapshots `sensor.solarsynk_day_grid_export` into `input_number.solarsynk_green_dumped_overnight` and resets `input_number.solarsynk_green_max_potential_dump` to `0`.
- From **06:00 onward**, triggers immediately whenever **PV energy**, **Today's Solar Exported**, or **Battery SOC** changes, backed up by an **hourly catch-up** and explicit runs between **23:55 and 23:59:30** before daily counters reset at midnight.
- Only ratchets `solarsynk_green_max_potential_dump` upward for the rest of the day, using `PV - sensor.solarsynk_today_solar_exported`.
- Runs in `queued` mode (`max: 3`) so back-to-back triggers around midnight or 04:00 don't drop each other.

### 2. Inverter Control - EV & Free Electricity

This automation watches both the Pod Point cable sensor and the EDF Free Electricity calendar entity, plus a **15-minute reconcile** check.

- **On an EV or Free Electricity state change**, it pushes all 24 inverter settings immediately so mid-slot sessions are handled right away.
- **Every 15 minutes**, it refreshes the SolarSynk slot sensors, waits 10 seconds, and only diffs and sends keys for the **currently active slot**—plus the **next slot** if it starts within the next **30 minutes**. That avoids unnecessary flash/EEPROM writes to the inverter throughout the day when distant slots don't need updating yet.
- On a sell night (`target_soc < 100` with no EV or free electricity session active):
  - **Slot 6 (`23:00-00:00`)** sets its target to `max(current_soc, min(100, 20 + green_pct))`. If the battery already has enough charge to cover the full surplus, it simply holds at `current_soc` and runs the house from the grid. If it's short, it charges just enough to reach `20% + green_pct` before midnight.
  - **Slot 1 (`00:00-02:00`)** disables charging, enables selling, and targets `sensor.solarsynk_target_soc_tonight`.
  - **Slot 2 (`02:00-06:00`)** recharges back to `100%`.
  - Once inside the `23:00-00:00` hold window or the `00:00-02:00` sell window, those slot targets lock so they don't shift mid-cycle.
- If the target SOC is **`100`**, both Slot 6 and Slot 1 stay in normal charge mode.

## Installing and setting it up

### Step 1: Install the integrations and SolarSynk app

1. Install **[HomeAssistant-EDFEnergy](https://github.com/stevekirtley/HomeAssistant-EDFEnergy)** and **[pod-point-home-assistant-component](https://github.com/NikNakk/pod-point-home-assistant-component)** (for example via HACS) and configure your EDF and Pod Point accounts.
2. In Home Assistant, go to **Settings > Add-ons > Add-on Store** and add the **[solarsynkv2](https://github.com/BlythMeister/solarsynkv2)** repository.
3. Install the **SolarSynk** app, enter your inverter credentials/dongle details in the configuration tab, and start the app.
4. Confirm that your SolarSynk sensors appear in Home Assistant (including `sensor.solarsynk_battery_soc`, `sensor.solarsynk_day_pv_energy`, `sensor.solarsynk_day_grid_export`, and the `prog1` to `prog6` slot sensors).

### Step 2: Create the required helpers

Go to **Settings > Devices & Services > Helpers > + Create Helper** and add the two **Number** helpers plus the **Text** helper used by SolarSynk:

<details markdown="1">
<summary><strong>1. SolarSynk Green Dumped Overnight</strong> (<code>input_number.solarsynk_green_dumped_overnight</code>)</summary>

- **Helper type:** `Number`
- **Name:** `SolarSynk Green Dumped Overnight`
- **Minimum value:** `0`
- **Maximum value:** `100`
- **Step size:** `0.1`
- **Unit of measurement:** `kWh`
- **Display mode:** `Input field` (box)
- **Icon:** `mdi:transmission-tower-export`

</details>

<details markdown="1">
<summary><strong>2. SolarSynk Green Max Potential Dump</strong> (<code>input_number.solarsynk_green_max_potential_dump</code>)</summary>

- **Helper type:** `Number`
- **Name:** `SolarSynk Green Max Potential Dump`
- **Minimum value:** `0`
- **Maximum value:** `100`
- **Step size:** `0.1`
- **Unit of measurement:** `kWh`
- **Display mode:** `Input field` (box)
- **Icon:** `mdi:battery-arrow-up`

</details>

<details markdown="1">
<summary><strong>3. SolarSynk Inverter Settings</strong> (<code>input_text.solarsynk_inverter_settings</code>)</summary>

- **Helper type:** `Text`
- **Name:** `solarsynk_inverter_settings`
- **Minimum length:** `0`
- **Maximum length:** `255` (required so JSON batches of up to 6 keys fit cleanly)
- **Display mode:** `text`
- **Icon:** `mdi:lead-pencil`

</details>

### Step 3: Create the UI template sensors

Go to **Settings > Devices & Services > Helpers > + Create Helper > Template > Template a sensor** and add the following three sensors (adjust `total_kwh` and `floor_soc` if your battery capacity or minimum reserve differ). You can also set **Display precision** to `1` in each sensor's settings so every row on the dashboard matches cleanly.

<details markdown="1">
<summary><strong>1. SolarSynk Today Solar Exported</strong></summary>

- **Name:** `SolarSynk Today Solar Exported`
- **Unit of measurement:** `kWh`
- **Device class:** `Energy`
- **State template:**

{% raw %}
```jinja2
{% set total_export = states('sensor.solarsynk_day_grid_export') | float(0) %}
{% set dumped = states('input_number.solarsynk_green_dumped_overnight') | float(0) %}
{{ ([0, total_export - dumped] | max) | round(2) }}
```
{% endraw %}

</details>

<details markdown="1">
<summary><strong>2. SolarSynk Target SOC Tonight</strong></summary>

- **Name:** `SolarSynk Target SOC Tonight`
- **Unit of measurement:** `%`
- **Device class:** `Battery`
- **State template:**

{% raw %}
```jinja2
{% set max_potential = states('input_number.solarsynk_green_max_potential_dump') | float(0) %}
{% set total_kwh = 10.64 %}
{% set floor_soc = 20 %}
{% set current_soc = states('sensor.solarsynk_battery_soc') | float(0) %}
{% set green_pct = ((max_potential / total_kwh) * 100) | int %}
{% set target_soc = [floor_soc, (current_soc | round(0) | int) - green_pct] | max %}
{{ 100 if (max_potential <= 0.5 or target_soc >= (current_soc | round(0) | int)) else target_soc }}
```
{% endraw %}

</details>

<details markdown="1">
<summary><strong>3. SolarSynk Estimated Export Tonight</strong></summary>

- **Name:** `SolarSynk Estimated Export Tonight`
- **Unit of measurement:** `kWh`
- **Device class:** `Energy`
- **State template:**

{% raw %}
```jinja2
{% set total_kwh = 10.64 %}
{% set current_soc = states('sensor.solarsynk_battery_soc') | float(0) | round(0) | int %}
{% set target_soc = states('sensor.solarsynk_target_soc_tonight') | int(100) %}
{{ 0.0 if target_soc >= current_soc else ((current_soc - target_soc) / 100 * total_kwh) | round(2) }}
```
{% endraw %}

</details>

### Step 4: Add the automations

1. Open **Settings > Automations & Scenes > Create Automation > Create new automation**.
2. Switch to **Edit in YAML** and paste in both automations below.
3. Update the placeholder entity IDs to match your setup:
   - `calendar.edf_energy_YOUR_ACCOUNT_free_electricity_session`
   - `binary_sensor.YOUR_CHARGER_cable_status`
   - `floor_soc` and `10.64` if your reserve or battery capacity differ.
4. Save both automations and run a manual trigger on `Inverter Control - EV & Free Electricity` to confirm it writes a JSON batch to `input_text.solarsynk_inverter_settings` and clears cleanly.

<details markdown="1">
<summary><strong>Click to view YAML: SolarSynk - Track Green Max Potential Dump</strong></summary>

{% raw %}
```yaml
alias: SolarSynk - Track Green Max Potential Dump
description: >-
  At 04:00 (after the overnight dump finishes), snapshots the actual exported
  kWh into solarsynk_green_dumped_overnight and resets
  solarsynk_green_max_potential_dump to 0. From 06:00 onward, ratchets the max
  potential dump upward immediately on PV, solar export, or SOC changes, with
  an hourly catch-up and late-night safety net.
triggers:
  - trigger: time
    at: '04:00:00'
    id: morning_reset
  - trigger: state
    entity_id:
      - sensor.solarsynk_day_pv_energy
      - sensor.solarsynk_today_solar_exported
      - sensor.solarsynk_battery_soc
    id: track
  - trigger: time_pattern
    minutes: 0
    id: track
  - trigger: time
    at:
      - '23:55:00'
      - '23:56:00'
      - '23:57:00'
      - '23:58:00'
      - '23:59:00'
      - '23:59:30'
    id: track
actions:
  - choose:
      # 1. 04:00: Record actual overnight dump & reset today's potential to 0
      - conditions:
          - condition: trigger
            id: morning_reset
        sequence:
          - action: input_number.set_value
            target:
              entity_id: input_number.solarsynk_green_dumped_overnight
            data:
              value: "{{ states('sensor.solarsynk_day_grid_export') | float(0) }}"
          - action: input_number.set_value
            target:
              entity_id: input_number.solarsynk_green_max_potential_dump
            data:
              value: 0

      # 2. 06:00 - 23:59: Ratchet up today's unexported solar
      - conditions:
          - condition: trigger
            id: track
          - condition: template
            value_template: "{{ now().hour >= 6 }}"
        sequence:
          - variables:
              pv: "{{ states('sensor.solarsynk_day_pv_energy') | float(0) }}"
              today_solar_export: "{{ states('sensor.solarsynk_today_solar_exported') | float(0) }}"
              new_potential: "{{ ([0, pv - today_solar_export] | max) | round(2) }}"
              current_potential: "{{ states('input_number.solarsynk_green_max_potential_dump') | float(0) }}"
          - condition: template
            value_template: "{{ new_potential > current_potential }}"
          - action: input_number.set_value
            target:
              entity_id: input_number.solarsynk_green_max_potential_dump
            data:
              value: "{{ new_potential }}"
mode: queued
max: 3
```
{% endraw %}

</details>

<details markdown="1">
<summary><strong>Click to view YAML: Inverter Control - EV & Free Electricity</strong></summary>

{% raw %}
```yaml
alias: Inverter Control - EV & Free Electricity
description: >-
  On sell nights, holds the battery at its current SOC 23:00-00:00 (importing
  house load from the grid)—or tops it up just enough to cover yesterday's
  snapshotted surplus solar above the 20% floor—exports 00:00-02:00 (never
  below 20% SOC), then charges 02:00-06:00 for the next day. Otherwise charges
  23:00-06:00. Pushes full SolarSynk settings on EV/Free Electricity state
  changes and reconciles only the active slot (plus the next slot when within
  30 minutes) every 15 minutes.
triggers:
  - trigger: state
    id: state_change
    entity_id:
      - calendar.edf_energy_YOUR_ACCOUNT_free_electricity_session
    to:
      - 'on'
      - 'off'
  - trigger: state
    id: state_change
    entity_id:
      - binary_sensor.YOUR_CHARGER_cable_status
    to:
      - 'on'
      - 'off'
  - trigger: time_pattern
    id: reconcile
    minutes: '/15'
conditions: []
actions:
  - alias: 1. Current State Flags & Active/Next Slot
    variables:
      free_elec: >-
        {{ is_state('calendar.edf_energy_YOUR_ACCOUNT_free_electricity_session',
        'on') }}
      car_plugged: '{{ is_state(''binary_sensor.YOUR_CHARGER_cable_status'', ''on'') }}'
      force_send: '{{ trigger.id == ''state_change'' }}'
      now_mins: '{{ now().hour * 60 + now().minute }}'
      current_slot: >-
        {% set m = now().hour * 60 + now().minute %}
        {% if m < 120 %}1
        {% elif m < 360 %}2
        {% elif m < 720 %}3
        {% elif m < 1080 %}4
        {% elif m < 1380 %}5
        {% else %}6
        {% endif %}
      next_slot: >-
        {% set m = now().hour * 60 + now().minute %}
        {% if m >= 90 and m < 120 %}2
        {% elif m >= 330 and m < 360 %}3
        {% elif m >= 690 and m < 720 %}4
        {% elif m >= 1050 and m < 1080 %}5
        {% elif m >= 1350 and m < 1380 %}6
        {% elif m >= 1410 %}1
        {% else %}0
        {% endif %}
  - alias: 2. Desired Settings (Edit Here)
    variables:
      floor_soc: 20
      in_sell_window: '{{ now().hour < 2 }}'
      in_hold_window: '{{ now().hour == 23 }}'
      current_soc: '{{ states(''sensor.solarsynk_battery_soc'') | float(0) | round(0) | int }}'
      max_potential: '{{ states(''input_number.solarsynk_green_max_potential_dump'') | float(0) }}'
      green_pct: '{{ ((max_potential / 10.64) * 100) | int }}'
      required_soc: '{{ [100, floor_soc + green_pct] | min }}'
      slot1_sell_cap: |-
        {% if in_sell_window %}
          {{ states('sensor.solarsynk_prog1_capacity') | int(floor_soc) }}
        {% else %}
          {{ states('sensor.solarsynk_target_soc_tonight') | int(100) }}
        {% endif %}
      slot6_hold_cap: |-
        {% if in_hold_window %}
          {{ states('sensor.solarsynk_prog6_capacity') | int(current_soc) }}
        {% else %}
          {{ [current_soc, required_soc] | max }}
        {% endif %}
      allow_sell: |-
        {% if free_elec or car_plugged %}
          false
        {% elif in_sell_window %}
          {{ states('sensor.solarsynk_prog1_sell_enable') == '1' }}
        {% else %}
          {{ slot1_sell_cap | int(100) < 100 }}
        {% endif %}
      times_payload: '{"sellTime1":"00:00","sellTime2":"02:00","sellTime3":"06:00","sellTime4":"12:00","sellTime5":"18:00","sellTime6":"23:00"}'
      cap_payload: |-
        {% if free_elec %}
          {"cap1":"100","cap2":"100","cap3":"100","cap4":"100","cap5":"100","cap6":"100"}
        {% elif car_plugged %}
          {"cap1":"100","cap2":"100","cap3":"20","cap4":"20","cap5":"20","cap6":"100"}
        {% elif allow_sell %}
          {"cap1":"{{ slot1_sell_cap }}","cap2":"100","cap3":"20","cap4":"20","cap5":"20","cap6":"{{ slot6_hold_cap }}"}
        {% else %}
          {"cap1":"100","cap2":"100","cap3":"20","cap4":"20","cap5":"20","cap6":"100"}
        {% endif %}
      time_payload: |-
        {% if free_elec %}
          {"time1on":"true","time2on":"true","time3on":"true","time4on":"true","time5on":"true","time6on":"true"}
        {% elif car_plugged %}
          {"time1on":"true","time2on":"true","time3on":"false","time4on":"false","time5on":"false","time6on":"true"}
        {% elif allow_sell %}
          {"time1on":"false","time2on":"true","time3on":"false","time4on":"false","time5on":"false","time6on":"true"}
        {% else %}
          {"time1on":"true","time2on":"true","time3on":"false","time4on":"false","time5on":"false","time6on":"true"}
        {% endif %}
      sell_payload: |-
        {% if allow_sell %}
          {"sellTime1En":"1","sellTime2En":"0","sellTime3En":"0","sellTime4En":"0","sellTime5En":"0","sellTime6En":"0"}
        {% else %}
          {"sellTime1En":"0","sellTime2En":"0","sellTime3En":"0","sellTime4En":"0","sellTime5En":"0","sellTime6En":"0"}
        {% endif %}
  - alias: 3. Refresh SolarSynk Sensors (Reconcile / Manual Only)
    if:
      - condition: template
        value_template: '{{ not force_send }}'
    then:
      - action: homeassistant.update_entity
        target:
          entity_id:
            - sensor.solarsynk_prog1_time
            - sensor.solarsynk_prog2_time
            - sensor.solarsynk_prog3_time
            - sensor.solarsynk_prog4_time
            - sensor.solarsynk_prog5_time
            - sensor.solarsynk_prog6_time
            - sensor.solarsynk_prog1_capacity
            - sensor.solarsynk_prog2_capacity
            - sensor.solarsynk_prog3_capacity
            - sensor.solarsynk_prog4_capacity
            - sensor.solarsynk_prog5_capacity
            - sensor.solarsynk_prog6_capacity
            - sensor.solarsynk_prog1_charge
            - sensor.solarsynk_prog2_charge
            - sensor.solarsynk_prog3_charge
            - sensor.solarsynk_prog4_charge
            - sensor.solarsynk_prog5_charge
            - sensor.solarsynk_prog6_charge
            - sensor.solarsynk_prog1_sell_enable
            - sensor.solarsynk_prog2_sell_enable
            - sensor.solarsynk_prog3_sell_enable
            - sensor.solarsynk_prog4_sell_enable
            - sensor.solarsynk_prog5_sell_enable
            - sensor.solarsynk_prog6_sell_enable
      - delay:
          seconds: 10
  - alias: 4. Build Batches (Full on State Change, Active/Next Slot Otherwise, Max 6 Keys)
    variables:
      payload_batches: >-
        {% set t = times_payload if times_payload is mapping else times_payload
        | from_json %} {% set c = cap_payload if cap_payload is mapping else
        cap_payload | from_json %} {% set on = time_payload if time_payload is
        mapping else time_payload | from_json %} {% set s = sell_payload if
        sell_payload is mapping else sell_payload | from_json %} {% set ns =
        namespace(diff={}) %}

        {% set slots = [1, 2, 3, 4, 5, 6] if force_send else ([current_slot | int] + ([next_slot | int] if next_slot | int > 0 else [])) %}

        {% for i in slots %}
          {% set tk = 'sellTime' ~ i %}
          {% if force_send or states('sensor.solarsynk_prog' ~ i ~ '_time') != t[tk] | string %}
            {% set ns.diff = dict(ns.diff, **{tk: t[tk]}) %}
          {% endif %}

          {% set ck = 'cap' ~ i %}
          {% if force_send or states('sensor.solarsynk_prog' ~ i ~ '_capacity') != c[ck] | string %}
            {% set ns.diff = dict(ns.diff, **{ck: c[ck]}) %}
          {% endif %}

          {% set ok = 'time' ~ i ~ 'on' %}
          {% if force_send or (states('sensor.solarsynk_prog' ~ i ~ '_charge') | lower) != (on[ok] | string | lower) %}
            {% set ns.diff = dict(ns.diff, **{ok: on[ok]}) %}
          {% endif %}

          {% set sk = 'sellTime' ~ i ~ 'En' %}
          {% if force_send or states('sensor.solarsynk_prog' ~ i ~ '_sell_enable') != s[sk] | string %}
            {% set ns.diff = dict(ns.diff, **{sk: s[sk]}) %}
          {% endif %}
        {% endfor %}

        {% set out = namespace(batches=[]) %} {% for chunk in ns.diff.items() |
        list | batch(6) %}
          {% set out.batches = out.batches + [dict(chunk) | to_json] %}
        {% endfor %} {{ out.batches }}
  - alias: 5. Send Batches to SolarSynk
    repeat:
      for_each: '{{ payload_batches }}'
      sequence:
        - action: input_text.set_value
          target:
            entity_id: input_text.solarsynk_inverter_settings
          data:
            value: '{{ repeat.item }}'
        - wait_for_trigger:
            - trigger: state
              entity_id: input_text.solarsynk_inverter_settings
              to: ''
          timeout: '00:02:00'
          continue_on_timeout: true
mode: restart
```
{% endraw %}

</details>

### Step 5: Optional read-only dashboard card

To keep an eye on the daily export numbers without risking accidental edits to the `input_number` helpers, this native `entities` card uses `type: simple-entity` and concise labels that fit cleanly on a phone screen:

<details markdown="1">
<summary><strong>Click to view YAML: Green Export Breakdown Card</strong></summary>

```yaml
type: entities
title: Green Export Breakdown
entities:
  - entity: input_number.solarsynk_green_max_potential_dump
    type: simple-entity
    name: Max Potential Dump
    icon: mdi:battery-arrow-up
  - entity: sensor.solarsynk_day_pv_energy
    name: Today's PV Generated
    icon: mdi:solar-power
  - type: divider
  - entity: input_number.solarsynk_green_dumped_overnight
    type: simple-entity
    name: Dumped Overnight (04:00)
    icon: mdi:transmission-tower-export
  - entity: sensor.solarsynk_today_solar_exported
    name: Today's Solar Exported
    icon: mdi:solar-panel
  - type: divider
  - entity: sensor.solarsynk_estimated_export_tonight
    name: Estimated Export Tonight
    icon: mdi:battery-charging-outline
  - entity: sensor.solarsynk_target_soc_tonight
    name: Target SOC Tonight
    icon: mdi:battery-check-outline
```

</details>

Everything has been running reliably since I put it in place, keeping the battery topped up for cheap hours without ever accidentally draining bought electricity back to the grid.