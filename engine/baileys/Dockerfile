# syntax=docker/dockerfile:1.7

FROM node:20-alpine

ENV NODE_ENV=production

RUN apk add --no-cache ffmpeg tzdata

WORKDIR /app

COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

COPY --chown=node:node src/ ./src/
COPY --chown=node:node openapi.json ./

RUN mkdir -p /app/sessions && chown -R node:node /app/sessions

USER node

EXPOSE 3002

HEALTHCHECK --interval=15s --timeout=5s --start-period=10s --retries=3 \
    CMD node -e "fetch('http://127.0.0.1:' + (process.env.PORT || 3002) + '/docs').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "src/index.js"]
