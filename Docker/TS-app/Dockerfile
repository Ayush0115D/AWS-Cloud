FROM node:20-alpine3.19 AS base

# Stage 1: Install development dependencies and compile TypeScript
FROM base AS builder
WORKDIR /home/build

COPY package*.json ./
COPY tsconfig.json ./

RUN npm install

COPY src/ ./src/
RUN npm run build

# Stage 2: Copy only the compiled app and install production dependencies
FROM base AS runner
WORKDIR /home/app

COPY --from=builder /home/build/dist dist/
COPY --from=builder /home/build/package*.json .

RUN npm install --omit=dev
CMD ["npm", "start"]