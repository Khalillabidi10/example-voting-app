# Stage 1: install production dependencies
FROM node:24-bookworm-slim AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev && npm cache clean --force


# Stage 2: production image
FROM node:24-bookworm-slim AS final

ENV NODE_ENV=production
ENV PORT=4000

WORKDIR /app

# Create a non-root user
RUN groupadd --gid 10001 app && \
    useradd --uid 10001 --gid app --no-create-home --shell /usr/sbin/nologin app

# Copy production dependencies and application
COPY --from=build --chown=10001:10001 /app/node_modules ./node_modules
COPY --chown=10001:10001 package.json server.js ./
COPY --chown=10001:10001 views ./views

USER 10001:10001

EXPOSE 4000

# Health check
HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
    CMD ["node", "-e", "require('http').get('http://127.0.0.1:4000/', r => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"]

# Exec-form command
CMD ["node", "server.js"]
