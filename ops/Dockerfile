# syntax=docker/dockerfile:1.28.0@sha256:bb22d9815c728170f72750f4e5b0d672e06176142e1d602c7e66c050100b7e5b
# One image: the NestJS API on Bun, serving the built SPA. Build from the repo root:
#   docker build -f ops/Dockerfile -t mado .
FROM oven/bun:1.4.5@sha256:3aa040e5445efa09d75bb428a64ba50db13e2b3ac9b6b0c7f145615f62b2ee18 AS manifests
WORKDIR /app
COPY package.json bun.lock tsconfig.base.json ./
COPY apps/api/package.json apps/api/
COPY apps/web/package.json apps/web/
COPY apps/desktop/package.json apps/desktop/
COPY packages/contract/package.json packages/contract/
COPY packages/db/package.json packages/db/
COPY packages/ui/package.json packages/ui/

FROM manifests AS build
RUN --mount=type=cache,target=/root/.bun/install/cache bun install --frozen-lockfile
COPY packages packages
COPY apps/web apps/web
RUN cd apps/web && bunx vite build

FROM manifests AS prod-deps
RUN --mount=type=cache,target=/root/.bun/install/cache bun install --frozen-lockfile --production

FROM oven/bun:1.4.5-slim@sha256:b780593f3e10918cbdaec3d5a08d52224b9198069a65eb47812085c2ec007643 AS runtime
WORKDIR /app
ENV NODE_ENV=production \
    PORT=4100 \
    WEB_DIST=/app/apps/web/dist
COPY --from=prod-deps /app ./
COPY packages/contract packages/contract
COPY packages/db packages/db
COPY apps/api apps/api
COPY --from=build /app/apps/web/dist apps/web/dist
COPY ops/entrypoint.sh /usr/local/bin/mado-entrypoint
# Last, so a new version only changes this layer.
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
USER bun
EXPOSE 4100
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s \
  CMD bun -e "fetch('http://127.0.0.1:' + (process.env.PORT || 4100) + '/manifest.webmanifest').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
ENTRYPOINT ["/usr/local/bin/mado-entrypoint"]
