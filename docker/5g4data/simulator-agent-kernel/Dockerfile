# syntax=docker/dockerfile:1

ARG AGENT_PACKAGE=5g4data-intent-generating-agent

FROM node:22-slim AS builder

ARG AGENT_PACKAGE

WORKDIR /src/SimulatorAgentKernel

COPY SimulatorAgentKernel/package.json SimulatorAgentKernel/package-lock.json ./
RUN npm ci

COPY SimulatorAgentKernel/ ./
COPY SimulatorAgentPackages/${AGENT_PACKAGE}/ /src/SimulatorAgentPackages/${AGENT_PACKAGE}/

RUN cp .env.example .env && \
    rm -rf "/src/agents/${AGENT_PACKAGE}" && \
    npx tsx src/index.ts package load --no-container "../SimulatorAgentPackages/${AGENT_PACKAGE}" && \
    rm -f "/src/agents/${AGENT_PACKAGE}/.env" "/src/agents/${AGENT_PACKAGE}/.env.example"

FROM node:22-slim AS runtime

ARG AGENT_PACKAGE

WORKDIR /app

COPY --from=builder /src/agents/${AGENT_PACKAGE}/package.json /src/agents/${AGENT_PACKAGE}/package-lock.json ./
RUN npm ci --omit=dev && \
    TSX_VERSION=$(node -p "require('./package.json').devDependencies.tsx") && \
    npm install --no-save "tsx@${TSX_VERSION}"

COPY --from=builder /src/agents/${AGENT_PACKAGE}/ ./

ENV API_SERVER_ENABLED=true
ENV API_SERVER_HOST=0.0.0.0

EXPOSE 3011

CMD ["./node_modules/.bin/tsx", "src/index.ts", "--debug"]
