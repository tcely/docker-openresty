# syntax=docker/dockerfile:1
# Dockerfile - Debian 13 Trixie - DEB version
# https://github.com/openresty/docker-openresty

ARG RESTY_IMAGE_BASE="debian"
ARG RESTY_IMAGE_CODENAME="trixie"
ARG RESTY_IMAGE_TAG="${RESTY_IMAGE_CODENAME}-slim"
ARG REPO_BASE="tcely.github.io/openresty-repo-docker-mirror"
ARG RESTY_APT_REPO="https://${REPO_BASE}"
ARG RESTY_APT_PGP="https://${REPO_BASE}/openresty-mirror.asc"
ARG RESTY_APT_ARCH="amd64,arm64"
ARG RESTY_DEB_VERSION="=1.31.9.1-1~bookworm1"
ARG RESTY_LUAROCKS_VERSION="3.13.0"

FROM ${RESTY_IMAGE_BASE}:${RESTY_IMAGE_TAG} AS deb-cache

ARG RESTY_APT_REPO
ARG RESTY_APT_PGP
ARG RESTY_APT_ARCH
ARG RESTY_DEB_VERSION

RUN rm -f /etc/apt/apt.conf.d/docker-clean \
    && mkdir -p /pkgs/partial /etc/apt/keyrings \
    && DEBIAN_FRONTEND=noninteractive apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        busybox \
        ca-certificates \
        curl \
    && curl -fsSL "${RESTY_APT_PGP}" -o /etc/apt/keyrings/openresty-mirror.asc \
    && chown root:root /etc/apt/keyrings/openresty-mirror.asc \
    && chmod 00644 /etc/apt/keyrings/openresty-mirror.asc \
    && printf > /etc/apt/sources.list.d/openresty.list -- \
        'deb [arch=%s signed-by=/etc/apt/keyrings/openresty-mirror.asc] %s %s openresty\n' \
        "${RESTY_APT_ARCH}" "${RESTY_APT_REPO}" "${RESTY_IMAGE_CODENAME}" \
    && DEBIAN_FRONTEND=noninteractive apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --download-only --no-install-recommends \
        -o Dir::Cache::Archives="/pkgs" \
        openresty${RESTY_DEB_VERSION} \
        openresty-debug${RESTY_DEB_VERSION} \
        openresty-valgrind${RESTY_DEB_VERSION} \
        openresty-resty${RESTY_DEB_VERSION} \
        openresty-opm${RESTY_DEB_VERSION} \
        openresty-openssl3-dev \
        openresty-pcre2-dev \
        openresty-zlib-dev \
    && find /pkgs -type f ! -name 'openresty*.deb' -ls -delete

