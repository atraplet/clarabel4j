FROM mcr.microsoft.com/devcontainers/base:resolute

RUN apt-get update \
    && apt-get install -y shfmt libmkl-rt \
    && chmod a+x /usr/lib/x86_64-linux-gnu/libmkl_rt.so \
    && rm -rf /var/lib/apt/lists/*

USER vscode

RUN curl -fsSL https://chatgpt.com/codex/install.sh | sh \
    && codex --version

RUN archive="$(mktemp)" \
    && curl -fsSL 'https://download.java.net/java/early_access/jextract/25/2/openjdk-25-jextract+2-4_linux-x64_bin.tar.gz' -o "$archive" \
    && mkdir -p /home/vscode/jextract \
    && tar -xzf "$archive" --strip-components=1 -C /home/vscode/jextract \
    && rm "$archive"

RUN archive="$(mktemp)" \
    && curl -fsSL 'https://github.com/async-profiler/async-profiler/releases/download/v4.6/async-profiler-4.6-linux-x64.tar.gz' -o "$archive" \
    && mkdir -p /home/vscode/async-profiler \
    && tar -xzf "$archive" --strip-components=1 -C /home/vscode/async-profiler \
    && rm "$archive"

RUN printf '\n%s\n' \
    'export MAVEN_REPOSITORY="$HOME/.m2/repository"' \
    'export LD_LIBRARY_PATH="/usr/lib/x86_64-linux-gnu"' \
    'export PATH="$HOME/.local/bin:$HOME/jextract/bin:$HOME/async-profiler/bin:$PATH"' \
    >> /home/vscode/.bashrc
