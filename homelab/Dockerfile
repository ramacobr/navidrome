# Navidrome 0.65.0 recompilado com Go e golang.org/x/net corrigidos.
# O restante vem da imagem oficial, com os pacotes do Alpine atualizados.
ARG GO_VERSION=1.27.5
ARG ND_VERSION=v0.65.0
ARG ND_SHA=b2debbb3

FROM node:lts-alpine AS ui
ARG ND_VERSION
RUN apk add --no-cache git
RUN git clone --depth 1 --branch "$ND_VERSION" https://github.com/navidrome/navidrome.git /src
WORKDIR /src/ui
RUN npm ci && NODE_OPTIONS=--max-old-space-size=2048 npm run build -- --outDir=/build

FROM golang:${GO_VERSION}-alpine AS build
ARG ND_VERSION
ARG ND_SHA
RUN apk add --no-cache gcc musl-dev zlib-dev git file
RUN git clone --depth 1 --branch "$ND_VERSION" https://github.com/navidrome/navidrome.git /src
WORKDIR /src
COPY --from=ui /build ./ui/build
RUN --mount=type=cache,target=/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build \
    go get golang.org/x/net@v0.64.0 \
 && CGO_ENABLED=1 go build -p 2 -tags=netgo,sqlite_fts5 \
      -ldflags="-w -s -linkmode=external -extldflags '-latomic' \
        -X github.com/navidrome/navidrome/consts.gitSha=$ND_SHA \
        -X github.com/navidrome/navidrome/consts.gitTag=$ND_VERSION" \
      -o /out/navidrome . \
 && ./release/verify-binary.sh /out/navidrome

FROM deluan/navidrome:0.65.0
# O pacote sqlite é só o comando de terminal: o Navidrome traz o SQLite compilado
# no binário. Removê-lo tira da imagem as CVEs desse pacote.
# As versões mínimas corrigem CVEs: o build falha se alguma não vier.
RUN apk upgrade --no-cache \
 && apk del --no-cache sqlite \
 && ! apk info -e sqlite \
 && apk info -e 'busybox>=1.37.0-r24' \
 && apk info -e 'ssl_client>=1.37.0-r24'
COPY --from=build /out/navidrome /app/navidrome
