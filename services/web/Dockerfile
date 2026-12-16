FROM node:24-alpine@sha256:0b019592717d952c939500c73f855a8441f7b6d0b9ad4b4cdcaf086c7de477c4 AS build
WORKDIR /build
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY biome.json tsconfig.json ./
COPY scripts ./scripts
COPY src ./src
COPY test ./test
RUN npm run check && npm run build

FROM nginx/nginx-unprivileged:1.31-alpine@sha256:49e1d0154e09907c0042c8ac6c48b760c3f1a36d0859bbe29be7738134d794b8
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
