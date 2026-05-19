ARG TRF_RELEASE_VERSION=4.09.1
ARG TRF_RUNTIME_VERSION=4.09
ARG TRF_TAG_COMMIT=8c4af0f32ca1da631d7b8ac1da35486d7a122e23
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG TRF_RELEASE_VERSION
ARG TRF_RUNTIME_VERSION
ARG TRF_TAG_COMMIT
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            autoconf \
            automake \
            build-essential \
            ca-certificates \
            git; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    git clone --depth 1 --branch "v${TRF_RELEASE_VERSION}" https://github.com/Benson-Genomics-Lab/TRF.git trf; \
    cd trf; \
    test "$(git rev-parse HEAD)" = "${TRF_TAG_COMMIT}"; \
    ./configure --prefix=/usr/local; \
    make -j"$(nproc)"; \
    mkdir -p \
      /opt/trf/bin \
      /opt/trf/share/doc/trf \
      /opt/trf/share/licenses/trf; \
    install -m 0755 src/trf /opt/trf/bin/trf; \
    install -m 0644 README.md INSTALL history.txt /opt/trf/share/doc/trf/; \
    install -m 0644 COPYING /opt/trf/share/licenses/trf/COPYING; \
    /opt/trf/bin/trf -v 2>&1 | grep -F "Tandem Repeats Finder, Version ${TRF_RUNTIME_VERSION}" >/dev/null

FROM debian:12-slim

LABEL maintainer="taffish@163.com"

ARG TRF_RELEASE_VERSION
ARG TRF_RUNTIME_VERSION
ENV DEBIAN_FRONTEND=noninteractive

COPY --from=builder /opt/trf /opt/trf

RUN set -eux; \
    ln -sf /opt/trf/bin/trf /usr/local/bin/trf

ENV PATH=/opt/trf/bin:${PATH}

RUN set -eux; \
    command -v trf >/dev/null; \
    command -v ldd >/dev/null; \
    trf -v 2>&1 | grep -F "Tandem Repeats Finder, Version ${TRF_RUNTIME_VERSION}" >/dev/null; \
    { trf 2>&1 || true; } | grep -F "Please use:" >/dev/null; \
    ldd "$(command -v trf)" | grep -F "libc" >/dev/null; \
    mkdir -p /tmp/trf-check-ngs; \
    cd /tmp/trf-check-ngs; \
    printf '>chr1\nACACACACACACACACACACACACACACACACACACACAC\n>chr2\nTTTAGGGTTTAGGGTTTAGGGTTTAGGGTTTAGGG\n' > tiny.fa; \
    trf tiny.fa 2 7 7 80 10 20 20 -ngs > repeats.dat; \
    grep -F "@chr1" repeats.dat >/dev/null; \
    grep -F "@chr2" repeats.dat >/dev/null; \
    grep -F "TTTAGGG" repeats.dat >/dev/null; \
    mkdir -p /tmp/trf-check-files; \
    cd /tmp/trf-check-files; \
    printf '>chr1\nACACACACACACACACACACACACACACACACACACACAC\n>chr2\nTTTAGGGTTTAGGGTTTAGGGTTTAGGGTTTAGGG\n' > tiny.fa; \
    { trf tiny.fa 2 7 7 80 10 20 20 -d -m -h >/tmp/trf-check-files.log 2>&1 || true; }; \
    test -s tiny.fa.2.7.7.80.10.20.20.dat; \
    test -s tiny.fa.2.7.7.80.10.20.20.mask; \
    grep -F "Sequence: chr1" tiny.fa.2.7.7.80.10.20.20.dat >/dev/null; \
    grep -F "NNNN" tiny.fa.2.7.7.80.10.20.20.mask >/dev/null; \
    mkdir -p /tmp/trf-check-html; \
    cd /tmp/trf-check-html; \
    printf '>chr1\nACACACACACACACACACACACACACACACACACACACAC\n>chr2\nTTTAGGGTTTAGGGTTTAGGGTTTAGGGTTTAGGG\n' > tiny.fa; \
    { trf tiny.fa 2 7 7 80 10 20 20 >/tmp/trf-check-html.log 2>&1 || true; }; \
    test -s tiny.fa.2.7.7.80.10.20.20.summary.html; \
    test -s tiny.fa.s1.2.7.7.80.10.20.20.1.html; \
    grep -F "Tandem Repeats Finder" tiny.fa.2.7.7.80.10.20.20.summary.html >/dev/null; \
    rm -rf /tmp/trf-check-ngs /tmp/trf-check-files /tmp/trf-check-files.log /tmp/trf-check-html /tmp/trf-check-html.log

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=trf
