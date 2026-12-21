# Build stage
FROM --platform=$BUILDPLATFORM node:22-alpine AS build
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code and build files
COPY . .

# Build for production with correct base href
ARG BASE_HREF=/unisystem/
ARG API_URL=/unisystem-api/api
RUN node -e 'const fs=require("fs"); fs.writeFileSync("src/environments/environment.prod.ts", "export const environment = " + JSON.stringify({production:true,apiUrl:process.env.API_URL}) + ";\n")'
RUN npm run build -- --configuration production --base-href="$BASE_HREF"

# Runtime stage with nginx
FROM nginx:1.30.8-alpine3.24-slim@sha256:e9eaa7298465eab06d618c51556fdcf3fb5061f9ff40bd28ee898fbd7ee7f900 AS final

# Mude APK_REFRESH para forçar novo apk upgrade quando o cache de build segurar pacotes vulneráveis
ARG APK_REFRESH=2026-12-21
RUN echo "apk refresh: ${APK_REFRESH}" \
    && cp -a /etc/nginx /tmp/nginx-orig \
    && apk upgrade --no-cache \
    && rm -rf /etc/nginx \
    && mv /tmp/nginx-orig /etc/nginx \
    && mkdir -p /run/nginx

WORKDIR /usr/share/nginx/html

# Remove default nginx files
RUN rm -rf ./*

# Copy built files
COPY --from=build /app/dist/frontend/browser ./

# Copy nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
    CMD wget -qO- -T 5 http://127.0.0.1/ >/dev/null 2>&1 || exit 1

CMD ["nginx", "-g", "daemon off;"]
