FROM nats:2.15-alpine@sha256:558394a23dd3c36f2d3a64b51865fd09908010e80a542cea5e75c2af543ed62a
LABEL org.opencontainers.image.source="https://github.com/aluppol/nanolink" \
      org.opencontainers.image.licenses="AGPL-3.0-only" \
      org.opencontainers.image.description="NanoLink queue: NATS JetStream with a file store"
COPY nats.conf /etc/nats/nanolink.conf
RUN mkdir -p /data && chown 1000:1000 /data
USER 1000:1000
EXPOSE 4222
ENTRYPOINT ["nats-server"]
CMD ["--config", "/etc/nats/nanolink.conf"]
