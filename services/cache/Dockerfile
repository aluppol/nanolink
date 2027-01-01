FROM valkey/valkey:8.1-alpine@sha256:082126f460d612af52b7266ca1b20e870a2f03487c680fabd1d6c053f6d2d6b1
LABEL org.opencontainers.image.source="https://github.com/aluppol/nanolink" \
      org.opencontainers.image.licenses="AGPL-3.0-only" \
      org.opencontainers.image.description="NanoLink cache: Valkey without persistence that evicts the keys nearest expiry first"
COPY --chmod=0755 start-valkey valkey-health /usr/local/bin/
USER valkey
EXPOSE 6379
ENTRYPOINT ["tini", "--", "start-valkey"]
