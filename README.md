# GoodWe SEMS+ EU: Battery Charging Control with Node-RED

Start or stop **Immediate Charging** from Node-RED using the same commands as the
GoodWe SEMS+ web portal. The flow runs on a separate tab, so it can be used
alongside an existing SEMS+ monitoring and InfluxDB setup without changing it.
**InfluxDB is not required for battery control.**

This is an unofficial community project. The integration was tested on one EU
installation with a GoodWe GW8K-ET and a Pylon battery. Other models, regions,
and account roles have not been verified.

## Requirements

- A running Node-RED instance. The flow uses core nodes only and does not
  require external JavaScript modules.
- A SEMS+ account with permission to operate the target device. Read access
  to the plant is not enough.
- The inverter serial number and the SEMS+ plant ID.

## Setup

1. **Check permissions in SEMS+.** Use the same account you intend to use in
   Node-RED. Confirm that it can operate **Immediate Charging** for your plant.
   Only run a live test when you actually want charging to start or stop.
2. **Capture the browser login values.** Open Developer Tools → Network,
   enable **Preserve log**, filter for `cross-login`, and sign in. Select the
   successful **POST**, not the `OPTIONS` request. Copy `pwd` from **Payload**
   and `uuid` from **Headers → Request Headers**. Use the exact browser `pwd`
   value; do not put your plain-text password into the flow.
3. **Import and configure the flow.** In **SEMS+ Login vorbereiten**, fill in
   `account`, `browserPwd`, and `uuid` locally. In **Ladebefehl bauen**, set
   `INVERTER_SN` and `PLANT_ID`. For the tested installation, the portal sent
   the **inverter** serial number as `sn`, not the Pylon battery serial number.
   `plantId` is the plant UUID, not a serial number.
4. **Preview before sending.** Keep `LIVE = false`, deploy, and click
   **Start charging** and **Stop charging** separately. The preview runs the
   login and builds the request, but sends no charging command. Check that each
   preview matches the corresponding portal request for your device. START and
   STOP use distinct function IDs; do not assume those IDs are universal.
5. **Run a live test.** Set `LIVE = true`, deploy, and click only the command
   you intend to run. HTTP `200` with API code `00000` means the API reported
   success. Verify the actual charging state separately in SEMS+.

## Troubleshooting

| Result | What to check |
| --- | --- |
| HTTP `200`, API `100025` | Test the same command in SEMS+ with the same account. In the tested setup, the original integration account could read data but lacked control permissions. An authorized integration account resolved the issue. |
| Portal and Node-RED behave differently | First confirm that both use the same account. If another flow repeatedly logs in with that account, pause its polling briefly while testing in the portal, then restore it. |
| API `00000`, but no visible state change | Check the device state in SEMS+. API success is not independent confirmation that the battery changed state. |
| Timeout or no response | Check the device state before trying again. Do not retry automatically. |

**Stop charging** is the portal command used to end Immediate Charging.
It is not a general switch to disable normal PV charging. This flow does not
change the charge cut-off SOC or the charging power setting.

## Before sharing an export

Treat the browser `pwd` as a password. Do not publish email addresses, `pwd`
values, session tokens, UUIDs, plant IDs, serial numbers, or browser network
captures. Replace installation-specific values with placeholders and ship the
flow with `LIVE = false`. The public flow should have no scheduled commands,
no trigger on deploy, and no automatic retries.
