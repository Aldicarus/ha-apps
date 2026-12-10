# Changelog

## 0.6.3-viu.3

- Neolink reduced to what this app uses: the RTSP bridge, over TCP, plus the PTZ of the camera.
- PTZ over MQTT (up, down, left, right, presets) when the MQTT service (Mosquitto) is available.
- Removed the `uid` option: cameras are reached by IP address only.

## 0.6.3-viu.2

- Watchdog: Home Assistant restarts the app if the RTSP port stops answering.

## 0.6.3-viu.1

- First version: Neolink 0.6.3-rc.2 with the three RTSP fixes, on Debian trixie.
