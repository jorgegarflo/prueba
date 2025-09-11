#======================
# Stage 1: Dependencias
#======================
FROM node AS prod-deps
WORKDIR /app
COPY package.json package.json
COPY . .
RUN npm ci --omit=dev && npm cache clean --force

#======================
# Stage 2: Produción
#======================
FROM node AS prod
WORKDIR /app
COPY --from=prod-deps /app/node_modules ./node_modules
COPY app.js .

CMD [ "node","app.js"]
