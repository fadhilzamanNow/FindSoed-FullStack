FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY prisma ./prisma
RUN npx prisma generate

COPY . .

EXPOSE 3500

CMD ["sh", "-c", "npx prisma migrate deploy && npx ts-node seed.ts || true && npx ts-node src/index.ts"]
