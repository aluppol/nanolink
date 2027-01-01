FROM nats:2.15-alpine@sha256:fa092d225d8f01cf6a2e8dd0cb51f2dc9457a4cabc47996c18eb1c0bd79aa523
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
