FROM node:18-alpine
WORKDIR /app

# Copy package.json first for faster rebuilds
COPY package.json ./
RUN npm ci --only=production

COPY index.js ./

EXPOSE 3000
CMD ["node", "index.js"]
