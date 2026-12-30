# Neolink

Some Reolink cameras (the plain E1, Argus, Lumus and others) only speak Reolink's own
protocol ("Baichuan", port 9000): no RTSP, no ONVIF, and the official Reolink
integration does not take them without a Reolink Home Hub or NVR. Neolink speaks that
protocol and serves each camera as an RTSP stream.

## Configuration

One entry per camera under `cameras`:

- `name`: the path of its streams (lowercase letters, digits and `_`).
- `address`: the camera's IP and port, for example `192.168.1.10:9000`. Reserve that IP for
  the camera in your router (DHCP reservation): Neolink does not follow it if it changes.
- `username` and `password`: the camera's own (by default the user is `admin`). If the
  camera rejects them, the log says so and Neolink tries again only every 30 minutes, so that
  a wrong password is not sent over and over: fix it in the options (that restarts the app).

The streams are then at:

- `rtsp://<Home Assistant host>:8554/<name>/mainStream` (full resolution)
- `rtsp://<Home Assistant host>:8554/<name>/subStream` (low resolution)

From Home Assistant itself, `rtsp://127.0.0.1:8554/<name>/subStream`. Add them with
the **Generic Camera** integration (stream source only).

The RTSP server has no authentication: anyone on your network can open the streams.
Do not forward port 8554 to the internet.

## PTZ

If the MQTT service of Home Assistant is available (the Mosquitto app and the MQTT
integration), the app listens on these topics, with `<name>` the camera name:

- `neolink/<name>/control/ptz`: `up`, `down`, `left` or `right`, and optionally an
  amount (32 is one second of movement).
- `neolink/<name>/control/ptz/preset`: the number of a saved preset.
- `neolink/<name>/control/ptz/assign`: `<number> <name>` saves the current position.

Each command is answered with `OK` or `FAIL` on `neolink/<name>/status/ptz`.

## What is different from upstream Neolink

Upstream 0.6.3-rc.2 (August 2024) accepts RTSP clients but never delivers video with a
recent GStreamer (found with 1.28): the video track never reaches the client. Three
fixes in the [`viu` branch](https://github.com/Aldicarus/neolink/tree/viu) of the fork:

1. The appsrc state is left to the RTSP media pipeline (Neolink set it to PAUSED before
   the rest of the pipeline was active, and the source task stopped for good).
2. The appsrcs are `Stream` instead of `Seekable` (the seek on media prepare flushed
   the queue and dropped the first keyframe).
3. The media factory suspend mode is `None` instead of `Reset` (the reset after
   DESCRIBE made h264parse forget the SPS/PPS and drop every frame until the next
   keyframe).

The fork is reduced to the RTSP bridge (over TCP, by IP address) and the PTZ over MQTT;
all the rest of upstream was removed.

Tested with a Reolink E1, firmware v3.2.0.4858.
