# Dockerfile - UsbShare Relay Server
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# Socat + OpenSSL + CA certs
RUN apt update && apt install -y socat openssl ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# Self-signed cert for TLS (client connects with verify=0)
RUN mkdir -p /etc/usbshare && \
    openssl req -x509 -newkey rsa:2048 -nodes \
    -keyout /etc/usbshare/relay.key \
    -out /etc/usbshare/relay.crt \
    -days 3650 -subj "/CN=usbshare-relay" && \
    cat /etc/usbshare/relay.crt /etc/usbshare/relay.key > /etc/usbshare/relay.pem && \
    chmod 600 /etc/usbshare/relay.*

# Ports: 8443 (TLS for clients), 57341 (TCP for technicians)
EXPOSE 8443 57341

# Bidirectional relay: TLS(8443) <-> TCP(57341)
CMD ["socat", \
  "OPENSSL-LISTEN:8443,cert=/etc/usbshare/relay.pem,verify=0,fork,reuseaddr", \
  "TCP-LISTEN:57341,fork,reuseaddr,bind=0.0.0.0"]