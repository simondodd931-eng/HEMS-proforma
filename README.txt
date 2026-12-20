HEMS hospital proforma - installable offline app
=================================================

What this is
  A web app (PWA). Once installed from any HTTPS address it is stored on the
  device and runs with no internet: no maps, no online data, all maths on-device.
  Your hospital list is stored on the device only, never in these files.

1. Put it somewhere HTTPS, once (any of these)
  - Your IT team / intranet web server: copy all files in this folder.
  - GitHub Pages (free): new repository -> upload all files -> Settings ->
    Pages -> Deploy from branch "main" -> wait a minute for the link.
  - Netlify Drop (free): drag this whole folder onto app.netlify.com/drop.

2. Install on each device (needs internet this once)
  - iPad / iPhone: open the link in Safari -> Share -> Add to Home Screen.
  - Android: open in Chrome -> menu (three dots) -> Install app.
  - Windows / Mac: open in Chrome or Edge -> install icon in the address bar.
  Wait until the header shows "Ready offline", then you can go offline.

3. Test before relying on it
  Turn on flight mode, close the app fully, reopen it from the icon.

Loading your hospitals
  Add them in the app, or use Import to paste a CSV. Then use Download backup
  and keep the backup file safe. Each device keeps its own list, so import
  the backup on every crew device.

Updating the app later
  Replace index.html, change VERSION in sw.js (e.g. hems-proforma-v2), upload.
  Devices pick up the update next time they open the app online.
  Hospital lists on the devices are kept.

iPhone/iPad note
  Safari may clear data for web apps that are not opened for several weeks.
  Opening it from the home-screen icon now and then, and keeping a backup,
  protects against this.
