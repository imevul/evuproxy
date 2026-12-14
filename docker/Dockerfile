# Pinned by digest for reproducible builds. Dependabot proposes updates (.github/dependabot.yml).
# To bump by hand, use the digest from `docker buildx imagetools inspect nginx:<tag>`.
FROM nginx:1.29-alpine@sha256:5616878291a2eed594aee8db4dade5878cf7edcb475e59193904b198d9b830de
RUN apk add --no-cache curl

# Identity for diagnostics / OCI consumers (passed from compose or CI).
ARG EVUPROXY_VERSION=dev
ARG EVUPROXY_REVISION=unknown
ARG EVUPROXY_CREATED=unknown
LABEL org.opencontainers.image.title="EvuProxy UI" \
      org.opencontainers.image.description="EvuProxy admin web UI (nginx)" \
      org.opencontainers.image.source="https://github.com/imevul/evuproxy" \
      org.opencontainers.image.version="${EVUPROXY_VERSION}" \
      org.opencontainers.image.revision="${EVUPROXY_REVISION}" \
      org.opencontainers.image.created="${EVUPROXY_CREATED}"

COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
COPY web /usr/share/nginx/html

# Upstream is injected at runtime via envsubst
COPY docker/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

EXPOSE 9080
ENTRYPOINT ["/entrypoint.sh"]
