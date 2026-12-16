FROM nats:2.14-alpine@sha256:311da47e2f31c26e99c623cd78d486a1e8ab039c49b32652770bb91a4f70512e
LABEL org.opencontainers.image.source="https://github.com/aluppol/nanolink" \
      org.opencontainers.image.licenses="AGPL-3.0-only" \
      org.opencontainers.image.description="NanoLink queue: NATS JetStream with a file store"
COPY nats.conf /etc/nats/nanolink.conf
RUN apk upgrade --no-cache \
 && mkdir -p /data && chown 1000:1000 /data
USER 1000:1000
EXPOSE 4222
ENTRYPOINT ["nats-server"]
CMD ["--config", "/etc/nats/nanolink.conf"]
