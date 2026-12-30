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

Go to **Settings > Devices & Services > Helpers** and create:

- **Number (`input_number.solarsynk_yesterday_green_kwh`)**: Minimum `0`, maximum `100` (or higher depending on your array), step `0.01`, unit `kWh`.
- **Text (`input_text.solarsynk_inverter_settings`)**: Maximum length `255` so JSON batches of up to 6 keys fit cleanly.

### Step 3: Add the automations

1. Open **Settings > Automations & Scenes > Create Automation > Create new automation**.
2. Switch to **Edit in YAML** and paste in both automations.
3. Update the entity IDs at the top to match your setup:
   - Your EDF Free Electricity calendar entity (`calendar.edf_energy_<your_account>_free_electricity_session`).
   - Your Pod Point cable binary sensor (`binary_sensor.<your_charger>_cable_status`).
   - `total_kwh` in the inverter control automation if your battery capacity differs from `10.64`.
   - `floor_soc` if you want a different minimum reserve than `20%`.
4. Save both automations and run a manual trigger on `Inverter Control - EV & Free Electricity` to confirm it writes a JSON batch to `input_text.solarsynk_inverter_settings` and clears cleanly.

Everything has been running reliably since I put it in place, keeping the battery topped up for cheap hours without ever accidentally draining bought electricity back to the grid.