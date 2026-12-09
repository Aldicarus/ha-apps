# Home Assistant App: Neolink

Serves Reolink cameras that have no RTSP of their own (E1, Argus, Lumus…) as RTSP
streams that Home Assistant can use, with
[Neolink](https://github.com/QuantumEntangledAndy/neolink).

It runs the [Aldicarus/neolink](https://github.com/Aldicarus/neolink) fork: upstream
0.6.3-rc.2 plus three fixes without which the RTSP server delivers no video with a
recent GStreamer. See [DOCS.md](DOCS.md).
