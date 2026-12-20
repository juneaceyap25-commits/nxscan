# NX Scan

An OBD2 scanner app for Android, made for the Yamaha NMAX (V3 / Tech Max) with an
ELM327 Bluetooth LE adapter such as the JFIND JF327.

Features: live RPM, speed, coolant temp, intake air temp, throttle, engine load,
intake pressure and battery voltage; read stored and pending fault codes; clear
codes; ride log (top speed, peak RPM, CSV copy); demo mode.

All the app code is in `www/index.html`. There is no tracking, no ads and no internet use.

## Build the APK (free, on GitHub)

1. Create a free account at github.com and make a new repository (e.g. `nxscan`).
2. On the repository page choose **Add file > Upload files**, drag in everything
   from this folder (including the hidden `.github` folder), and click **Commit**.
   Tip: if your computer hides the `.github` folder, upload the zip contents
   with GitHub Desktop, or create `.github/workflows/build-apk.yml` by hand with
   **Add file > Create new file** and paste its contents.
3. Open the **Actions** tab. The "Build NX Scan APK" job runs by itself (about 5-8 minutes).
4. When it shows a green tick, open the run and download **NXScan-apk** at the bottom.
   Unzip it to get `app-debug.apk`.
5. Copy the APK to your phone, open it, and allow "Install unknown apps" for your
   file manager when Android asks.

## Using it on the NMAX

1. Plug a Yamaha 3-pin to OBD2 (16-pin) cable into the diagnostic plug under the seat,
   then plug the JF327 into the cable.
2. Turn the ignition ON (engine can stay off).
3. Open NX Scan, tap **Connect adapter**, pick the adapter, and allow Bluetooth /
   Nearby devices / Location if asked.
4. If it doesn't show up, make sure the official JF327 app (or any other app) isn't
   connected to it at the same time.

Scooter ECUs report fewer values than cars; anything the ECU doesn't send shows a dash.
