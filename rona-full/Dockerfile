FROM node:22-alpine
WORKDIR /app
COPY --chown=node:node package.json server.mjs ./
COPY --chown=node:node public ./public
RUN mkdir -p /app/data && chown node:node /app/data
USER node
ENV PORT=3000 DATA_FILE=/app/data/store.json
EXPOSE 3000
CMD ["node","server.mjs"]
