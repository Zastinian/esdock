FROM --platform=$TARGETOS/$TARGETARCH node:14-bullseye-slim

LABEL author="Zastinian" maintainer="contact@hedystia.com"

ENV DEBIAN_FRONTEND=noninteractive

RUN sed -i \
        -e 's|deb.debian.org|archive.debian.org|g' \
        -e 's|security.debian.org|archive.debian.org|g' \
        /etc/apt/sources.list \
    && printf 'Acquire::Check-Valid-Until "false";\n' > /etc/apt/apt.conf.d/99no-check-valid-until \
    && apt-get update \
    && apt-get install -y --no-install-recommends --fix-missing \
        wget \
        ca-certificates \
        curl \
        tar \
        xz-utils \
        apt-utils \
        bash \
        python3 \
        build-essential \
        libtool \
        net-tools \
        dnsutils \
        xvfb \
        iproute2 \
        gnupg2 \
        pulseaudio \
        apt-transport-https \
        fonts-ipafont-gothic \
        fonts-wqy-zenhei \
        fonts-thai-tlwg \
        fonts-kacst \
        fonts-freefont-ttf \
        git \
    && ARCH="$(dpkg --print-architecture)" \
    && if [ "$ARCH" = "amd64" ]; then \
        install -d /usr/share/keyrings \
        && wget -qO - https://dl.google.com/linux/linux_signing_key.pub \
            | gpg --dearmor -o /usr/share/keyrings/google-chrome.gpg \
        && echo 'deb [arch=amd64 signed-by=/usr/share/keyrings/google-chrome.gpg] http://dl.google.com/linux/chrome/deb/ stable main' \
            > /etc/apt/sources.list.d/google-chrome.list \
        && apt-get update \
        && apt-get install -y --no-install-recommends google-chrome-stable \
        && ln -sf /usr/bin/google-chrome-stable /usr/bin/chromium-browser; \
    elif [ "$ARCH" = "arm64" ]; then \
        apt-get install -y --no-install-recommends chromium \
        && ln -sf /usr/bin/chromium /usr/bin/google-chrome-stable; \
    else \
        echo "Arquitectura no soportada: $ARCH"; exit 1; \
    fi \
    && rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    ARCH="$(uname -m)"; \
    if [ "$ARCH" = "x86_64" ]; then \
        curl -L https://johnvansickle.com/ffmpeg/releases/ffmpeg-release-amd64-static.tar.xz \
        | tar -xJ --strip-components=1 -C /usr/local/bin --wildcards '*/ffmpeg' '*/ffprobe'; \
    elif [ "$ARCH" = "aarch64" ]; then \
        curl -L https://johnvansickle.com/ffmpeg/releases/ffmpeg-release-arm64-static.tar.xz \
        | tar -xJ --strip-components=1 -C /usr/local/bin --wildcards '*/ffmpeg' '*/ffprobe'; \
    else \
        echo "Arquitectura no soportada: $ARCH"; exit 1; \
    fi

RUN useradd -m -d /home/container container
USER container
ENV USER=container HOME=/home/container
WORKDIR /home/container

COPY ./../entrypoint.sh /entrypoint.sh
CMD ["/bin/bash", "/entrypoint.sh"]
