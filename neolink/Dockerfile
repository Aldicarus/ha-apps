# https://developers.home-assistant.io/docs/apps/configuration
ARG BUILD_FROM=ghcr.io/home-assistant/base-debian:trixie-2026.11.1
FROM ${BUILD_FROM}

# Neolink, built from the Aldicarus/neolink fork by .github/workflows/neolink-binary.yaml
# on the same Debian release, so the GStreamer libraries match
ARG NEOLINK_VERSION=0.6.3-viu.3
ARG NEOLINK_SHA256_AARCH64=062aa251bcc026cf3ea3c8ca026025b13ade72f540f67cac138c21c0ee6821ed

# hadolint ignore=DL3008
RUN \
    apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        openssl \
        libgstreamer1.0-0 \
        libgstrtspserver-1.0-0 \
        gstreamer1.0-plugins-base \
        gstreamer1.0-plugins-good \
        gstreamer1.0-plugins-bad \
        gstreamer1.0-libav \
    && rm -rf /var/lib/apt/lists/*

ARG TARGETARCH
RUN \
    case "${TARGETARCH}" in \
        arm64) arch="aarch64" sha="${NEOLINK_SHA256_AARCH64}" ;; \
        *) echo "Unsupported TARGETARCH: ${TARGETARCH}" && exit 1 ;; \
    esac \
    && curl -sSLf -o /tmp/neolink.tar.gz \
        "https://github.com/Aldicarus/ha-apps/releases/download/neolink-${NEOLINK_VERSION}/neolink-${NEOLINK_VERSION}-trixie-${arch}.tar.gz" \
    && echo "${sha}  /tmp/neolink.tar.gz" | sha256sum -c - \
    && tar -xzf /tmp/neolink.tar.gz -C /usr/local/bin neolink \
    && rm /tmp/neolink.tar.gz \
    && neolink --version

COPY rootfs /

LABEL \
    io.hass.version="0.6.3-viu.3" \
    io.hass.type="app" \
    io.hass.arch="aarch64" \
    org.opencontainers.image.title="Home Assistant App: Neolink" \
    org.opencontainers.image.description="Reolink cameras without RTSP as RTSP streams" \
    org.opencontainers.image.source="https://github.com/Aldicarus/ha-apps" \
    org.opencontainers.image.licenses="AGPL-3.0-only"
