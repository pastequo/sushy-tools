ARG BASE_IMAGE=docker.io/library/python:3.12-slim-bookworm

FROM $BASE_IMAGE AS builder

ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        gcc \
        git \
        libc6-dev \
        libvirt-dev \
        pkg-config && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /src
COPY . .

RUN pip3 wheel --no-cache-dir --wheel-dir /wheels \
        . \
        libvirt-python \
        openstacksdk

FROM $BASE_IMAGE

LABEL org.opencontainers.image.authors="mbernard@redhat.com"
LABEL org.opencontainers.image.description="Sushy Tools container image"
LABEL org.opencontainers.image.documentation="https://docs.openstack.org/sushy-tools/latest/"
LABEL org.opencontainers.image.licenses="Apache-2.0"
LABEL org.opencontainers.image.source="https://github.com/pastequo/sushy-tools"
LABEL org.opencontainers.image.title="Sushy Tools"

ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        libvirt0 \
        openssh-client && \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /wheels /wheels
RUN pip3 install --no-cache-dir --no-index --find-links=/wheels \
        sushy-tools \
        libvirt-python \
        openstacksdk && \
    rm -rf /wheels

COPY build/redfish-emulator.sh /usr/local/bin/redfish-emulator.sh
RUN chmod 0755 /usr/local/bin/redfish-emulator.sh

CMD ["/usr/local/bin/redfish-emulator.sh"]
