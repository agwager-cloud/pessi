# Game server for the home server (replaces Render). Built from the repo root: the shared
# workspace is built first, then the server, which imports it.
FROM node:20-alpine
ENV PORT=3000
WORKDIR /app
COPY package.json ./
COPY client/package.json client/
COPY shared/package.json shared/
COPY server/package.json server/
# The lockfile points at a private package mirror that can't be reached from here, so it's ignored.
RUN npm install --workspace shared --workspace server --include-workspace-root=false --package-lock=false --no-audit --no-fund \
  && npm cache clean --force
COPY shared/ shared/
COPY server/ server/
RUN npm run build --workspace shared && npm run build --workspace server
WORKDIR /app/server
USER node
EXPOSE 3000
CMD ["node", "dist/index.js"]
