# syntax=docker/dockerfile:1

FROM node:24-alpine AS build

WORKDIR /workspace

COPY package.json yarn.lock ./
# hadolint ignore=DL3060
RUN --mount=type=cache,target=/root/.yarn-cache,sharing=locked \
    yarn install --frozen-lockfile --cache-folder /root/.yarn-cache

COPY . .
RUN yarn build

FROM node:24-alpine AS prod-deps

WORKDIR /workspace

COPY package.json yarn.lock ./
# hadolint ignore=DL3060
RUN --mount=type=cache,target=/root/.yarn-cache,sharing=locked \
    yarn install --frozen-lockfile --production --cache-folder /root/.yarn-cache

FROM node:24-alpine

ARG APK_CACHE_BUST=1
# Patch OS packages, remove unneeded package managers (npm/yarn) to shrink CVE surface,
# and create a dedicated non-root user
RUN apk upgrade --no-cache && \
    rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx \
           /opt/yarn* /usr/local/bin/yarn /usr/local/bin/yarnpkg && \
    addgroup -S -g 10001 appgroup && \
    adduser -S -u 10001 -G appgroup -H -s /sbin/nologin appuser

WORKDIR /app

ENV NODE_ENV=production

COPY --from=prod-deps --chown=10001:10001 /workspace/node_modules ./node_modules
COPY --from=build --chown=10001:10001 /workspace/dist ./dist
COPY --chown=10001:10001 package.json ./

USER 10001:10001

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://127.0.0.1:8080/health || exit 1

ENTRYPOINT ["node", "dist/main.js"]
