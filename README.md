# Let's Encrypt renewal blueprint for Home Assistant

An automation blueprint that starts the Let's Encrypt app when the certificate is close to expiry, then restarts Home Assistant Core so the renewed certificate is loaded.

Based on [TJ-developer's gist](https://gist.github.com/TJ-developer/b216ee49b1f784ec8a699b5929416261). This repo adapts it for Home Assistant 2026.12.

## What changed from the gist

- Uses current syntax: `triggers:`, `conditions:` and `actions:`, with `trigger:` and `action:` in each item instead of `platform:` and `service:`.
- Uses `hassio.app_start` with an `app` selector instead of the legacy `hassio.addon_start`.
- Restarts Core with `homeassistant.restart` instead of `hassio.host_reboot`, so the host isn't rebooted.
- Guards against `unknown` and `unavailable` sensor states.
- Sends optional notifications to `notify` entities with `notify.send_message`, instead of a device ID.
- Declares `min_version: 2026.12.0`.
- Adds an optional Nginx restart (off by default). It uses `hassio.app_restart` and an Nginx app selector, defaulting to `core_nginx_proxy`. It runs before the Core restart.
- Adds an optional Mosquitto broker restart (off by default), with an optional Zigbee2MQTT restart 15 seconds later. Mosquitto reads the certificate files from the `ssl` folder only when it starts, so it needs its own restart; restarting Core doesn't update it. Defaults are `core_mosquitto` and `45df7312_zigbee2mqtt`.
- Moves the optional notifications to after the Core restart. Outside-window and failure notifications have separate toggles, both off by default. The outside-window message reports the certificate's days left and doesn't claim a renewal happened, because certbot skips renewal until the certificate is due.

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
   - **Restart Nginx (optional):** off by default. **Minutes until Nginx restart:** default 3. **Nginx app:** default `core_nginx_proxy`
   - **Restart Mosquitto broker (optional):** off by default. **Minutes until Mosquitto restart:** default 3. **Mosquitto broker app:** default `core_mosquitto`
   - **Restart Zigbee2MQTT after Mosquitto (optional):** off by default; runs 15 seconds after the Mosquitto restart, and only with it. **Zigbee2MQTT app:** default `45df7312_zigbee2mqtt`

   Restarting Home Assistant restarts only Core. If you are using the NGINX, Mosquitto broker or Zigbee2MQTT apps, they need to be restarted separately.

   **Notifications (optional, collapsed)**

   Notifications are optional. They use `notify` entities, such as `notify.mobile_app_<your_phone>`, sent with the `notify.send_message` action. After the blueprint's Core restart, at most one notification is sent: an outside-window message if the certificate is now outside the renewal window, or a failure message if it's still inside. Nothing is sent before the restart.
   - **Notification entity:** one or more `notify` entities. With none selected, nothing is sent.

   **Outside renewal window notification (optional, collapsed)**
   - **Send outside-window notification (optional):** off by default. Needs the Core restart to be on.
   - **Outside renewal window message title:** default "Let's Encrypt certificate check"
   - **Outside renewal window message:** default "Certificate check complete. {days} days until it expires."

   Renewal is decided by certbot, not the blueprint. With **Start on boot** on, certbot can renew whenever the app starts, including at boot, once its own rules say the certificate is due. The blueprint's window only controls when it starts the app and restarts Core. The notifications report the days left after that restart; they don't say whether certbot renewed.

   **Failure notification (optional, collapsed)**
   - **Send failure notification (optional):** off by default. Needs the Core restart to be on.
   - **Failure message title:** default "Certificate renewal failed"
   - **Failure message:** default "Certificate renewal failed. The certificate still expires in {days} days. Check the Let's Encrypt app log."

   In either message, `{days}` is replaced with the days until the certificate expires.

## Behavior and known limits

- The blueprint has two triggers: the daily check time, and Home Assistant starting.
- The daily check runs at the set time. If the certificate has fewer days left than the threshold, the blueprint starts the Let's Encrypt app, then runs the enabled restarts. Certbot decides on its own whether the certificate is due; see [Renewals outside the blueprint](#renewals-outside-the-blueprint).
- The startup run only sends the optional notification. It never starts the Let's Encrypt app or restarts anything.
- Running the automation manually (**Run actions**) skips the days-left condition. It starts the Let's Encrypt app and runs the enabled restarts, however many days are left, and the notification follows the restart.
- The restarts don't wait for proof that renewal succeeded. If restart is enabled, Core restarts after the delay whenever the check passes, even if renewal failed. If renewal keeps failing, Core restarts every day until the certificate is renewed. Turn on notifications to hear about it.
- The notifications rely on the Certificate Expiry sensor, which reads the certificate Home Assistant serves. That only changes when Core restarts, so notifications are sent at startup and only when the Core restart is on.
- At startup, the blueprint sends the notification only if its own last run was recent enough to have caused the restart: within the restart delays plus 30 minutes. It reads that from the automation's last-triggered time, which Home Assistant keeps across restarts. Other restarts send nothing. One exception: a second restart within that window after the notification sends it again, because the notification run counts as a run too.
- The Let's Encrypt app runs certbot when it starts and then exits. The blueprint starts it during the daily check when the certificate is inside the window.
- The order of restarts is Mosquitto (then Zigbee2MQTT), then Nginx, then Core. Each restart waits for its own delay, so the delays add up.
- The Mosquitto, Zigbee2MQTT and Nginx restarts have the same limit as the Core restart: they run whenever the check passes, even if renewal failed.

## Renewals outside the blueprint

The Let's Encrypt app runs certbot every time it starts, and certbot decides on its own whether the certificate is due for renewal. For Let's Encrypt's standard 90-day certificates, that's about 30 days before it expires:

- Certbot before 4.0 renews at a fixed 30 days before expiry.
- Certbot 4.0 and later renews when a third of the certificate's lifetime is left (half, if the lifetime is under 10 days), and may renew earlier when Let's Encrypt's renewal information (ARI) says to.

The blueprint's **Renew when fewer than this many days remain** setting doesn't change any of this.

If the Let's Encrypt app has **Start on boot** turned on, it starts with every host or Supervisor restart. Certbot then renews the certificate in the background as soon as certbot considers it due, which can be well before the blueprint's renewal window. The blueprint doesn't see these renewals and doesn't send a notification or restart anything afterward, so Home Assistant and the Nginx and Mosquitto apps can keep serving the old certificate until they're next restarted.

If you don't want that, turn off **Start on boot** for the Let's Encrypt app under **Settings → Apps → Let's Encrypt → Info**, and rely on the blueprint to renew within your **Renew when fewer than this many days remain** setting. Keep that setting under a third of the certificate's lifetime: 29 days or less for 90-day certificates, which is the most the setting allows. Then certbot treats the certificate as due whenever the blueprint starts the app. With a shorter certificate and a larger window, certbot skips the renewal, and with the Core restart on, Home Assistant restarts every day without renewing until the certificate is due.

With **Start on boot** off:

- Pressing **Start** on the app, or running the automation manually (**Run actions**), still starts the app, and certbot still renews if the certificate is due.
- The app's **force_renew** option makes certbot renew every time the app starts, whatever the days left. Keep it off unless you're forcing a renewal on purpose.
- The blueprint is the only thing that renews the certificate automatically. If the automation is turned off, or Home Assistant is down at the check time every day through the whole window, the certificate expires. A larger window gives more chances to renew.

## Screenshot

![The blueprint's settings in Home Assistant](docs/screenshot.jpg)

## Credit

Based on the original blueprint by [TJ-developer](https://gist.github.com/TJ-developer/b216ee49b1f784ec8a699b5929416261). The gist doesn't state a license.

## License

[MIT](LICENSE)
