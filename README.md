# Let's Encrypt renewal blueprint for Home Assistant

[![Lint](https://github.com/DerekSeaman/ha-cert-renewal-blueprint/actions/workflows/lint.yml/badge.svg)](https://github.com/DerekSeaman/ha-cert-renewal-blueprint/actions/workflows/lint.yml)

An automation blueprint that starts the Let's Encrypt app when the certificate is close to expiry, then restarts Home Assistant Core so the renewed certificate is loaded.

Based on [TJ-developer's gist](https://gist.github.com/TJ-developer/b216ee49b1f784ec8a699b5929416261). This repo adapts it for Home Assistant 2026.12.

## What changed from the gist

- Uses current syntax: `triggers:`, `conditions:` and `actions:`, with `trigger:` and `action:` in each item instead of `platform:` and `service:`.
- Uses `hassio.app_start` with an `app` selector instead of the legacy `hassio.addon_start`.
- Restarts Core with `homeassistant.restart` instead of `hassio.host_reboot`, so the host isn't rebooted.
- Guards against `unknown` and `unavailable` sensor states.
- Sends optional notifications to `notify` entities with `notify.send_message`, instead of a device ID.
- Declares `min_version: 2026.12.0`.
- Adds an optional Nginx restart (off by default). It uses `hassio.app_restart` and an Nginx app selector, defaulting to `core_nginx_proxy`. It runs after the notification and before the Core restart.
- Adds an optional Mosquitto broker restart (off by default), with an optional Zigbee2MQTT restart 15 seconds later. Mosquitto reads the certificate files from the `ssl` folder only when it starts, so it needs its own restart; restarting Core doesn't update it. Defaults are `core_mosquitto` and `45df7312_zigbee2mqtt`.
- Adds an optional failure notification (off by default). After Home Assistant starts, it checks whether the certificate is still inside the renewal window and, if so, notifies that the renewal failed.

## Import into Home Assistant

1. Click the button to open the import dialog in your Home Assistant instance:

   [![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FDerekSeaman%2Fha-cert-renewal-blueprint%2Fblob%2Fmain%2Fblueprints%2Fautomation%2FDerekSeaman%2Frenew_ssl_cert.yaml)

   Or, under **Settings → Automations & Scenes → Blueprints → Import blueprint**, paste:

   `https://github.com/DerekSeaman/ha-cert-renewal-blueprint/blob/main/blueprints/automation/DerekSeaman/renew_ssl_cert.yaml`

2. Or copy the file without GitHub. Copy `blueprints/automation/DerekSeaman/renew_ssl_cert.yaml` to `/config/blueprints/automation/DerekSeaman/` (File editor or Samba), then reload automations.

3. Create an automation from the blueprint. The inputs are grouped in three sections.

   **Certificate**
   - **Certificate Expiry Sensor:** required. `sensor.cert_expiry_timestamp_<your_host>_<port>` (find it under Settings → Devices & Services → Certificate Expiry)
   - **Let's Encrypt app:** default `core_letsencrypt`
   - **Renew when fewer than this many days remain:** default 7
   - **Certificate check time:** default 2:00 AM

   **Restarts**
   - **Restart Home Assistant Core after renewal:** on by default. **Minutes until restart:** default 5
   - **Restart Nginx (optional):** off by default. **Minutes until Nginx restart:** default 1. **Nginx app:** default `core_nginx_proxy`
   - **Restart Mosquitto broker (optional):** off by default. **Minutes until Mosquitto restart:** default 1. **Mosquitto broker app:** default `core_mosquitto`
   - **Restart Zigbee2MQTT after Mosquitto (optional):** off by default; runs 15 seconds after the Mosquitto restart, and only with it. **Zigbee2MQTT app:** default `45df7312_zigbee2mqtt`

   Restarting Home Assistant restarts only Core. If you are using the NGINX, Mosquitto broker or Zigbee2MQTT apps, they need to be restarted separately.

   **Notifications (optional, collapsed)**

   Notifications are optional and off by default. They use `notify` entities, such as `notify.mobile_app_<your_phone>`, sent with the `notify.send_message` action.
   - **Send notification (optional):** off by default. Sends a notification each time the daily check starts the Let's Encrypt app.
   - **Notification entity:** one or more `notify` entities. Needed for either notification; with none selected, nothing is sent.
   - **Notification title:** default "Let's Encrypt certificate check"
   - **Notification message:** default "Certificate was checked"
   - **Notify if renewal failed (optional):** off by default. Needs a notification entity and the Core restart.
   - **Renewal failure message (optional):** default "Certificate renewal failed. The certificate still expires in {days} days. Check the Let's Encrypt app log." `{days}` is replaced with the days until expiry.

## Behavior and known limits

- The blueprint has two triggers: the daily check time, and Home Assistant starting.
- The daily check runs at the set time. If the certificate has fewer days left than the threshold, the blueprint starts the Let's Encrypt app, sends the optional notification, then runs the enabled restarts. Certbot only renews when a certificate is within 30 days of expiry, so an early start is harmless.
- The startup run only checks for a failed renewal. It never starts the Let's Encrypt app or restarts anything, and does nothing unless the failure notification is on.
- Running the automation manually (**Run actions**) skips the days-left condition. It starts the Let's Encrypt app, sends the optional notification and runs the enabled restarts, however many days are left.
- The restarts don't wait for proof that renewal succeeded. If restart is enabled, Core restarts after the delay whenever the check passes, even if renewal failed. If renewal keeps failing, Core restarts every day until the certificate is renewed. Turn on the failure notification to hear about it.
- The failure notification relies on the Certificate Expiry sensor, which reads the certificate Home Assistant serves. That only changes when Core restarts, so the check runs at startup and only when the Core restart is on. If Home Assistant restarts for another reason after the certificate enters the window but before the daily check has tried a renewal, you get a failure notice early. The message gives the days left, so it stays accurate.
- The Let's Encrypt app runs certbot when it starts and then exits. The blueprint starts it during the daily check when the certificate is inside the window.
- The order of restarts is Mosquitto (then Zigbee2MQTT), then Nginx, then Core. Each restart waits for its own delay, so the delays add up.
- The Mosquitto, Zigbee2MQTT and Nginx restarts have the same limit as the Core restart: they run whenever the check passes, even if renewal failed.

## Automated checks

Every push and pull request runs three checks in GitHub Actions. Their rules and the blueprint check script are all in [`.github/workflows/lint.yml`](.github/workflows/lint.yml).

- **YAML lint:** `yamllint`, with line length turned off.
- **Markdown lint:** `markdownlint-cli2`, with line length turned off.
- **Home Assistant blueprint check:** loads the blueprint with the latest Home Assistant release and validates it the way Home Assistant does on import and load: the blueprint schema and selectors, that every `!input` is defined and every input is used, `min_version`, and, with defaults filled in, the triggers, conditions, actions and template syntax. It doesn't run the automation, so entity IDs, app slugs and services aren't checked.

## Credit

Based on the original blueprint by [TJ-developer](https://gist.github.com/TJ-developer/b216ee49b1f784ec8a699b5929416261). The gist doesn't state a license.

## License

[MIT](LICENSE)
