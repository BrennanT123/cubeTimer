# Dockerfile
FROM node:24.9.0 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:24.9.0 AS runtime
WORKDIR /app
RUN npm i -g serve
COPY --from=build /app/dist ./dist
EXPOSE 5173
# Bind to all interfaces
CMD ["serve", "-s", "-l", "tcp://0.0.0.0:5173", "dist"]
