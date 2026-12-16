FROM valkey/valkey:8.1-alpine@sha256:bed06242130285d540e3ab29a3a4128b72a05aeef0753d89320d5c1bd9a3998f
LABEL org.opencontainers.image.source="https://github.com/aluppol/nanolink" \
      org.opencontainers.image.licenses="AGPL-3.0-only" \
      org.opencontainers.image.description="NanoLink cache: Valkey without persistence that evicts the keys nearest expiry first"
COPY --chmod=0755 start-valkey valkey-health /usr/local/bin/
USER valkey
EXPOSE 6379
ENTRYPOINT ["tini", "--", "start-valkey"]
