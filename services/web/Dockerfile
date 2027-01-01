FROM node:24-alpine@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f AS build
WORKDIR /build
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY biome.json tsconfig.json ./
COPY scripts ./scripts
COPY src ./src
COPY test ./test
RUN npm run check && npm run build

FROM nginx/nginx-unprivileged:1.31-alpine@sha256:91ef99031c8597c197829080207d8c44cf057ec0f9bbd3b1bfe5824281b4900c
LABEL org.opencontainers.image.title="nanolink-web" \
      org.opencontainers.image.description="NanoLink entry service: the UI and the router in front of the API gateway, the notifier and the redirect service" \
      org.opencontainers.image.source="https://github.com/aluppol/nanolink" \
      org.opencontainers.image.licenses="AGPL-3.0-only"
USER root
RUN apk upgrade --no-cache
USER 101:101
COPY nginx/default.conf /etc/nginx/conf.d/default.conf
COPY nginx/security-headers.conf /etc/nginx/snippets/security-headers.conf
COPY nginx/ui-security-policy.conf /etc/nginx/snippets/ui-security-policy.conf
COPY --chmod=0755 bin/demo-reset /usr/local/bin/demo-reset
COPY --from=build /build/dist/ /usr/share/nginx/html/
RUN nginx -t
EXPOSE 8080
