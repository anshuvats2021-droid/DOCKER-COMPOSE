#stage 1 the building stage
FROM node:18-alpine AS builder

WORKDIR /builder-app

COPY package*.json ./
RUN npm install

COPY . .

RUN npm run build

#stage 2 the running stage
From node:22-alpine AS runner

WORKDIR /app

COPY --from=builder /builder-app/package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /builder-app/dist ./dist

CMD ["node", "dist/server.js"]