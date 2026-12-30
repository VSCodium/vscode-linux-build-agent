ARG REPO=alpine
ARG TAG=3.23
FROM ${REPO}:${TAG}

ARG NODE_VERSION="24.15.0"

RUN apk add g++ python3 make git bash curl perl pkgconfig libsecret-dev krb5-dev jq cmake github-cli

# setup nodejs repo
RUN curl -L -O https://unofficial-builds.nodejs.org/download/release/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64-musl.tar.gz && \
    tar -xzf node-v${NODE_VERSION}-linux-x64-musl.tar.gz && \
    cd node-v${NODE_VERSION}-linux-x64-musl && \
    cp -R * /usr/local/ && \
    cd .. && \
    rm -rf node-v${NODE_VERSION}-linux-x64-musl* && \
    node --version

# install node-gyp
RUN npm install -g node-gyp

RUN gh --version

RUN mkdir -p /root/vscode
WORKDIR /root/vscode
