ARG REPO=mcr.microsoft.com/mirror/docker/library/ubuntu
ARG TAG=20.04
FROM ${REPO}:${TAG}

ARG DEBIAN_FRONTEND=noninteractive
ARG NODE_VERSION="24.15.0"

# ubuntu keeps its i386/amd64 and other architecture repos separate
# the default i386/amd64 packages can be found in http://archive.ubuntu.com while all other architectures are in http://ports.ubuntu.com/
# add the required repos for ppc64el and only fetch i386/amd64 from archive.ubuntu.com (to prevent apt from erroring about missing architecture support)
RUN sed -i "s/^deb/deb [arch=amd64,i386]/g" /etc/apt/sources.list
RUN echo "deb [arch=ppc64el] http://ports.ubuntu.com/ focal main universe multiverse restricted" | tee -a /etc/apt/sources.list
RUN echo "deb [arch=ppc64el] http://ports.ubuntu.com/ focal-security main universe multiverse restricted" | tee -a /etc/apt/sources.list
RUN echo "deb [arch=ppc64el] http://ports.ubuntu.com/ focal-updates main universe multiverse restricted" | tee -a /etc/apt/sources.list
RUN dpkg --add-architecture ppc64el
RUN apt-get update && apt-get install -y --no-install-recommends \
  gcc-10-powerpc64le-linux-gnu \
  g++-10-powerpc64le-linux-gnu \
  binutils-powerpc64le-linux-gnu \
  build-essential \
  git \
  pkg-config \
  fakeroot \
  rpm \
  sudo \
  apt-transport-https \
  ca-certificates \
  libx11-dev:ppc64el \
  libx11-xcb-dev:ppc64el \
  libxkbfile-dev:ppc64el \
  libsecret-1-dev:ppc64el \
  libkrb5-dev:ppc64el \
  libatomic1:ppc64el \
  curl \
  gnupg \
  unzip \
  # VSCodium
  jq \
  cmake

# Set python3 as default
RUN update-alternatives --install /usr/bin/python python /usr/bin/python3 1
RUN python --version

# Setup Node.js
RUN curl -L -O https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-ppc64le.tar.gz && \
    tar -xzf node-v${NODE_VERSION}-linux-ppc64le.tar.gz && \
    cp -R node-v${NODE_VERSION}-linux-ppc64le/* /usr/local/ && \
    rm -rf node-v${NODE_VERSION}-linux-ppc64le* && \
    node --version

# install node-gyp
RUN npm install -g node-gyp

# Install GH
RUN sudo mkdir -m 0755 -p /etc/apt/keyrings
RUN curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/githubcli-archive-keyring.gpg
RUN echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
RUN sudo apt-get update && sudo apt-get install -y gh

# Set gcc-10 as default
RUN update-alternatives --install /usr/bin/gcc gcc /usr/bin/powerpc64le-linux-gnu-gcc-10 10
RUN update-alternatives --install /usr/bin/g++ g++ /usr/bin/powerpc64le-linux-gnu-g++-10 10

# Check compiler toolchain
RUN gcc --version
RUN g++ --version
RUN gh --version

RUN mkdir -p /root/vscode
WORKDIR /root/vscode

ENV AS=/usr/bin/powerpc64le-linux-gnu-as \
  AR=/usr/bin/powerpc64le-linux-gnu-ar \
  CC=/usr/bin/powerpc64le-linux-gnu-gcc-10 \
  CPP=/usr/bin/powerpc64le-linux-gnu-cpp-10 \
  CXX=/usr/bin/powerpc64le-linux-gnu-g++-10 \
  LD=/usr/bin/powerpc64le-linux-gnu-ld \
  PKG_CONFIG_PATH=/usr/lib/powerpc64le-linux-gnu/pkgconfig
