# syntax=docker/dockerfile:1

FROM ghcr.io/sparfenyuk/mcp-proxy:v0.15.3@sha256:9bd93abe8e84f7d50b9abff27ff751bbd6cd3178b9aa0e9d4e7f02de898414bf
ARG VERSION

# Alpine 3.23 ships Node 24; npm is only needed for the install
RUN apk add --no-cache nodejs \
    && apk add --no-cache --virtual .build-deps npm \
    && npm install -g --omit=dev --no-fund --no-audit "@bitbonsai/mcpvault@${VERSION}" \
    && npm cache clean --force \
    && apk del .build-deps \
    && mcpvault --version

USER nobody:nogroup
ENTRYPOINT ["catatonit", "--", "mcp-proxy"]
