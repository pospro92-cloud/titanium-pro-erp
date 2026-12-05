# syntax=docker/dockerfile:1

# Stage 1: build the frontend bundle (TypeScript + Vite)
FROM node:20-bookworm-slim AS builder

WORKDIR /app

ENV OPENBLAS_NUM_THREADS=1 \
    OMP_NUM_THREADS=1 \
    MKL_NUM_THREADS=1

COPY package.json package-lock.json tsconfig.json vite.config.ts ./
COPY scripts/build_bundle.js ./scripts/build_bundle.js
COPY src ./src

RUN npm ci --ignore-scripts
RUN npm run build:bundle

# Stage 2: runtime image (Node + Python)
FROM node:20-bookworm-slim AS runtime

WORKDIR /app

ENV NODE_ENV=production \
    TITANIUM_HTTP_PORT=3333 \
    TITANIUM_TEST_DATA_DIR=/app/data \
    PYTHONIOENCODING=utf-8 \
    PYTHONUTF8=1 \
    OPENBLAS_NUM_THREADS=1 \
    OMP_NUM_THREADS=1 \
    MKL_NUM_THREADS=1 \
    NUMEXPR_NUM_THREADS=1

# Python 3 runtime dependencies, plus the toolchain needed to build sqlite3 for Linux
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    python3-pil \
    python3-numpy \
    build-essential \
    python3-dev \
    && rm -rf /var/lib/apt/lists/*

COPY package.json package-lock.json ./
RUN npm ci --omit=dev --ignore-scripts \
    && npm rebuild sqlite3 \
    && apt-get purge -y --auto-remove build-essential python3-dev \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /app/app.bundle.js ./app.bundle.js
COPY index.html main.js db.js preload.js icon.ico icon.png ./
COPY ara.traineddata eng.traineddata ./
COPY lib ./lib
COPY resources ./resources
COPY TitaniumProPOS/database.db ./TitaniumProPOS/database.db
COPY engine ./engine
COPY scripts/tax ./scripts/tax
COPY scripts/python_bridge.js scripts/ocr_service.js scripts/ai_ocr_engine.js scripts/invoice_layout_engine.js ./scripts/

# Persistent directories for the SQLite database and automated backups
RUN mkdir -p /app/data /app/backups
VOLUME ["/app/data", "/app/backups"]

EXPOSE 3333

CMD ["node", "-e", "const db = require('./db'); db.whenDbReady().then(() => { console.log('Titanium Accountant Linux runtime DB ready.'); });"]
