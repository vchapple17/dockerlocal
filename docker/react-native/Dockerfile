FROM node:18-alpine

WORKDIR /app

# Install additional tools for React Native development
RUN apk add --no-cache \
    bash \
    curl \
    git \
    python3 \
    make \
    g++

# Copy package files
COPY package.json package-lock.json ./

# Install dependencies
RUN npm ci

# Copy project files
COPY . .

# Expose ports for Expo and Metro bundler
EXPOSE 8081 19000 19001

# Run Expo dev server
CMD ["npm", "start"]
