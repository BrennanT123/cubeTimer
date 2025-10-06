
FROM node:20-bookworm-slim AS deps
WORKDIR /app


RUN apt-get update -y \
    && apt-get install -y --no-install-recommends openssl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY package*.json ./
COPY prisma ./prisma


RUN npm ci --omit=dev




FROM node:20-bookworm-slim AS runtime
ENV NODE_ENV=production
WORKDIR /app


RUN apt-get update -y \
    && apt-get install -y --no-install-recommends openssl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY . .


COPY --from=deps /app/node_modules ./node_modules
COPY --from=deps /app/prisma ./prisma

COPY --from=deps /app/generated ./generated

EXPOSE 3000

CMD ["npm", "start"]
