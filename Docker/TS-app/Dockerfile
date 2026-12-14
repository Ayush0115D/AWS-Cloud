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
# //Security best practices
RUN addgroup --sytem --gid 1001 nodejs
RUN adduser --system --uid 1001 nodejs
USER nodejs
# //now this user have no access to the root permissions and can only access the files in the /home/app directory
EXPOSE 8000
# ENV PORT=8000 (If u have port already in code and do not want to use Expose command then you can use this )
CMD ["npm", "start"]