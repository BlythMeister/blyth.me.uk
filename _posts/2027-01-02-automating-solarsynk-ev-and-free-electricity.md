---
layout: post
title: "Automating SolarSynk with Home Assistant: EVs, Free Electricity, and Smart Export"
date: 2027-01-02
excerpt: How I use Home Assistant and the SolarSynk app to charge cheaply overnight, react to EV and free electricity sessions, and export only yesterday's surplus solar.
categories: [home-assistant]
tags: [home-assistant, solarsynk, solar, battery, ev, automation, edf]
---

Managing a home battery manually gets old quickly once you start juggling overnight tariffs, an EV charger, and ad-hoc free electricity sessions. I put together a pair of Home Assistant automations that handle the entire cycle automatically, talking directly to my inverter through my **[SolarSynk (solarsynkv2)](https://github.com/BlythMeister/solarsynkv2)** Home Assistant app.

## What the setup does

The goal is straightforward:

- Charge the battery to **100%** overnight during **23:00-00:00** and **02:00-06:00**.
- Between **00:00 and 02:00**, export only the unexported surplus solar generated the previous day, never dipping below a **20% SOC** floor.
- Hold off exporting completely if the EV is plugged in or a free electricity session is active.
- During free electricity sessions, charge across every time slot to **100%**.

## The integrations behind it

To know when a free electricity session is running and whether the car is plugged in, I rely on two community Home Assistant integrations (neither are mine, both work well):

- **[HomeAssistant-EDFEnergy](https://github.com/stevekirtley/HomeAssistant-EDFEnergy)** by Steve Kirtley, which brings my EDF Energy account data into Home Assistant, including a calendar entity for upcoming and active Free Electricity sessions.
- **[pod-point-home-assistant-component](https://github.com/NikNakk/pod-point-home-assistant-component)** by NikNakk, which integrates my Pod Point EV charger and exposes a binary sensor for whether the cable is plugged in.

## How the SolarSynk app runs and manages settings

My **[solarsynkv2](https://github.com/BlythMeister/solarsynkv2)** app acts as the bridge between Home Assistant and the inverter's 6 programmable time-of-use slots (`sellTime1` through `sellTime6`). It exposes live sensors for each slot's start time, target capacity, charge enable flag, and sell enable flag, alongside battery SOC and daily PV/export totals.

To write changes back to the inverter, the app watches a helper entity (`input_text.solarsynk_inverter_settings`). Whenever a JSON payload is written to that helper, the app picks it up, pushes those settings to the inverter, and clears the text helper back to an empty string (`''`) once done.

Because pushing too many parameters in one go can be unreliable, the automation chunks updates into **batches of up to 6 keys** and waits for the helper to clear (with a 2-minute timeout) before sending the next batch.

## The two automations

### 1. Snapshot Yesterday Green kWh

To know how much solar is safe to export after midnight, this automation calculates `day_pv_energy - day_grid_export` and stores it in `input_number.solarsynk_yesterday_green_kwh`.

- Runs every **15 minutes** from **06:00 onward**.
- Fires explicitly between **23:55 and 23:59:30** to catch the final total before daily counters reset at midnight.
- Resets on the first run of a new calendar day, then only ratchets upward for the rest of the day.
- Pauses completely between **00:00 and 05:59** so yesterday's snapshot stays locked while the export window runs.

### 2. Inverter Control - EV & Free Electricity

This automation watches both the Pod Point cable sensor and the EDF Free Electricity calendar entity, plus a **30-minute reconciliation loop** to catch any drift.

- **On a state change** (EV plugged/unplugged or free electricity starting/ending), it pushes all 24 inverter settings immediately.
- **On the 30-minute reconcile**, it refreshes the SolarSynk slot sensors, waits 10 seconds, compares them to the desired values, and only sends the keys that actually differ.
- When exporting is allowed (no EV, no free electricity, and yesterday's green energy is over **0.5 kWh**), it converts the snapshotted kWh into a percentage of the **10.64 kWh** battery capacity and sets `sellTime1` (`00:00-02:00`) to discharge down to `max(20%, current_soc - green_pct)`. Once inside the `00:00-02:00` window, it locks that target so it doesn't shift mid-discharge.

## Installing and setting it up

### Step 1: Install the integrations and SolarSynk app

1. Install **[HomeAssistant-EDFEnergy](https://github.com/stevekirtley/HomeAssistant-EDFEnergy)** and **[pod-point-home-assistant-component](https://github.com/NikNakk/pod-point-home-assistant-component)** (for example via HACS) and configure your EDF and Pod Point accounts.
2. In Home Assistant, go to **Settings > Add-ons > Add-on Store** and add the **[solarsynkv2](https://github.com/BlythMeister/solarsynkv2)** repository.
3. Install the **SolarSynk** app, enter your inverter credentials/dongle details in the configuration tab, and start the app.
4. Confirm that your SolarSynk sensors appear in Home Assistant (including `sensor.solarsynk_battery_soc`, `sensor.solarsynk_day_pv_energy`, `sensor.solarsynk_day_grid_export`, and the `prog1` to `prog6` slot sensors).

### Step 2: Create the required helpers

You can create these in the UI under **Settings > Devices & Services > Helpers**, or add the `input_number` helper directly in your `configuration.yaml`:

```yaml
input_number:
  solarsynk_yesterday_green_kwh:
    name: SolarSynk Yesterday Green kWh
    min: 0
    max: 100
    step: 0.01
    unit_of_measurement: kWh
    mode: box
    icon: mdi:solar-power
```

And make sure you also have the `input_text` helper configured for SolarSynk:

- **Text (`input_text.solarsynk_inverter_settings`)**: Maximum length `255` so JSON batches of up to 6 keys fit cleanly.

### Step 3: Add the automations

1. Open **Settings > Automations & Scenes > Create Automation > Create new automation**.
2. Switch to **Edit in YAML** and paste in both automations below.
3. Update the placeholder entity IDs to match your setup:
   - `calendar.edf_energy_YOUR_ACCOUNT_free_electricity_session`
   - `binary_sensor.YOUR_CHARGER_cable_status`
   - `total_kwh` in the inverter control automation if your battery capacity differs from `10.64`.
   - `floor_soc` if you want a different minimum reserve than `20%`.
4. Save both automations and run a manual trigger on `Inverter Control - EV & Free Electricity` to confirm it writes a JSON batch to `input_text.solarsynk_inverter_settings` and clears cleanly.

<details>
<summary><strong>Click to view YAML: SolarSynk - Snapshot Yesterday Green kWh</strong></summary>

```yaml
alias: SolarSynk - Snapshot Yesterday Green kWh
description: >-
  Captures unexported solar generation (PV - Export, brown-first) every 15
  minutes from 06:00 onward and explicitly at 23:55-23:59:30 before daily
  counters reset at midnight. The first run of each calendar day resets the
  value; subsequent runs only ratchet upward. Paused 00:00-05:59 so yesterday's
  snapshot stays locked.
triggers:
  - trigger: time_pattern
    minutes: /15
  - trigger: time
    at:
      - '23:55:00'
      - '23:56:00'
      - '23:57:00'
      - '23:58:00'
      - '23:59:00'
      - '23:59:30'
conditions:
  - condition: template
    value_template: '{{ now().hour >= 6 }}'
actions:
  - variables:
      pv: '{{ states(''sensor.solarsynk_day_pv_energy'') | float(0) }}'
      export: '{{ states(''sensor.solarsynk_day_grid_export'') | float(0) }}'
      new_val: '{{ ([0, pv - export] | max) | round(2) }}'
      current_val: '{{ states(''input_number.solarsynk_yesterday_green_kwh'') | float(0) }}'
      last_upd: '{{ states.input_number.solarsynk_yesterday_green_kwh.last_updated }}'
      first_run: >-
        {{ states.input_number.solarsynk_yesterday_green_kwh.last_updated.date()
        != now().date() }}
  - condition: template
    value_template: '{{ first_run or new_val > current_val }}'
  - action: input_number.set_value
    target:
      entity_id: input_number.solarsynk_yesterday_green_kwh
    data:
      value: '{{ new_val }}'
mode: single
```

</details>

<details>
<summary><strong>Click to view YAML: Inverter Control - EV & Free Electricity</strong></summary>

```yaml
alias: Inverter Control - EV & Free Electricity
description: >-
  Charges 23:00-00:00, exports only yesterday's snapshotted surplus solar
  00:00-02:00 (never below 20% SOC), then charges 02:00-06:00 for the next day.
  Pushes full SolarSynk settings on EV/Free Electricity state changes and
  reconciles differing keys every 30 minutes.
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
    minutes: /30
conditions: []
actions:
  - alias: 1. Current State Flags
    variables:
      free_elec: >-
        {{ is_state('calendar.edf_energy_YOUR_ACCOUNT_free_electricity_session',
        'on') }}
      car_plugged: '{{ is_state(''binary_sensor.YOUR_CHARGER_cable_status'', ''on'') }}'
      force_send: '{{ trigger.id == ''state_change'' }}'
  - alias: 2. Desired Settings (Edit Here)
    variables:
      total_kwh: 10.64
      floor_soc: 20
      current_soc: '{{ states(''sensor.solarsynk_battery_soc'') | float(0) }}'
      in_sell_window: '{{ now().hour < 2 }}'
      green_kwh: '{{ states(''input_number.solarsynk_yesterday_green_kwh'') | float(0) }}'
      green_pct: '{{ ((green_kwh | float / total_kwh) * 100) | round(0) | int }}'
      allow_sell: |-
        {% if free_elec or car_plugged %}
          false
        {% elif in_sell_window %}
          {{ states('sensor.solarsynk_prog1_sell_enable') == '1' }}
        {% else %}
          {{ green_kwh | float > 0.5 }}
        {% endif %}
      slot1_sell_cap: |-
        {% if in_sell_window %}
          {{ states('sensor.solarsynk_prog1_capacity') | int(floor_soc) }}
        {% else %}
          {{ [floor_soc, (current_soc | round(0) | int) - green_pct] | max }}
        {% endif %}
      times_payload: '{"sellTime1":"00:00","sellTime2":"02:00","sellTime3":"06:00","sellTime4":"12:00","sellTime5":"18:00","sellTime6":"23:00"}'
      cap_payload: |-
        {% if free_elec %}
          {"cap1":"100","cap2":"100","cap3":"100","cap4":"100","cap5":"100","cap6":"100"}
        {% elif car_plugged %}
          {"cap1":"100","cap2":"100","cap3":"20","cap4":"20","cap5":"20","cap6":"100"}
        {% elif allow_sell %}
          {"cap1":"{{ slot1_sell_cap }}","cap2":"100","cap3":"20","cap4":"20","cap5":"20","cap6":"100"}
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
  - alias: 4. Build Batches (Full on State Change, Diff Otherwise, Max 6 Keys)
    variables:
      payload_batches: >-
        {% set t = times_payload if times_payload is mapping else times_payload
        | from_json %} {% set c = cap_payload if cap_payload is mapping else
        cap_payload | from_json %} {% set on = time_payload if time_payload is
        mapping else time_payload | from_json %} {% set s = sell_payload if
        sell_payload is mapping else sell_payload | from_json %} {% set ns =
        namespace(diff={}) %}

        {% for i in range(1, 7) %}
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

</details>

Everything has been running reliably since I put it in place, keeping the battery topped up for cheap hours without ever accidentally draining bought electricity back to the grid.