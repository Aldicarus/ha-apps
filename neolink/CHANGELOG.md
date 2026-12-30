# Changelog

## 0.6.3-viu.4

- No more `admin`/`123456`: Neolink used to "discover" the camera by logging in with that
  password before the real login, a failed login on every try, until the camera started closing
  those connections and Neolink stayed at "Discovery failed". Now one connection per try, with
  the camera's own username and password only.
- Reconnection that does not hammer the camera: switched off, a try every 10 s, logged once; a
  rejected login, a try every 30 minutes and the app keeps running (it used to stop, and the
  watchdog restarted it with the same login straight away); anything else, from 1 s up to a
  minute between tries.
- This binary was built on a Mac, in a Debian 13 arm64 VM with the same steps as the workflow,
  because GitHub Actions was not assigning runners that night; see its release notes.

## 0.6.3-viu.3

- Neolink reduced to what this app uses: the RTSP bridge, over TCP, plus the PTZ of the camera.
- PTZ over MQTT (up, down, left, right, presets) when the MQTT service (Mosquitto) is available.
- Removed the `uid` option: cameras are reached by IP address only.

## 0.6.3-viu.2

- Watchdog: Home Assistant restarts the app if the RTSP port stops answering.

## 0.6.3-viu.1

- First version: Neolink 0.6.3-rc.2 with the three RTSP fixes, on Debian trixie.
