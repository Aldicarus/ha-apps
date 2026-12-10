# Home Assistant App: Neolink

Serves a Reolink camera that has no RTSP of its own (an E1) as an RTSP stream that Home
Assistant can use, and moves it (pan/tilt) over MQTT, with
[Neolink](https://github.com/QuantumEntangledAndy/neolink).

It runs the [Aldicarus/neolink](https://github.com/Aldicarus/neolink) fork: upstream
0.6.3-rc.2 reduced to that, plus three fixes without which the RTSP server delivers no
video with a recent GStreamer. See [DOCS.md](DOCS.md).
