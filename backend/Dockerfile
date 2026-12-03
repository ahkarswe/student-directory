FROM node:20-alpine AS documentdb-ca

RUN apk add --no-cache ca-certificates curl \
    && curl --fail --silent --show-error --location \
      https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem \
      --output /global-bundle.pem

FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --omit=dev

COPY --chown=node:node src ./src
COPY --from=documentdb-ca /global-bundle.pem /etc/ssl/certs/global-bundle.pem

ENV NODE_ENV=production
ENV PORT=5000
ENV UPLOAD_DIR=/uploads

RUN mkdir -p /uploads && chown -R node:node /uploads /app

USER node

EXPOSE 5000

CMD ["npm", "start"]
