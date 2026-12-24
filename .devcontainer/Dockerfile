FROM mcr.microsoft.com/devcontainers/base:resolute

RUN apt-get update \
    && apt-get install -y shfmt libmkl-rt \
    && chmod a+x /usr/lib/x86_64-linux-gnu/libmkl_rt.so \
    && rm -rf /var/lib/apt/lists/*

USER vscode

RUN archive="$(mktemp)" \
    && curl -fsSL 'https://download.java.net/java/early_access/jextract/25/2/openjdk-25-jextract+2-4_linux-x64_bin.tar.gz' -o "$archive" \
    && mkdir -p /home/vscode/jextract \
    && tar -xzf "$archive" --strip-components=1 -C /home/vscode/jextract \
    && rm "$archive"

RUN printf '\n%s\n' \
    'export MAVEN_REPOSITORY="$HOME/.m2/repository"' \
    'export LD_LIBRARY_PATH="/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"' \
    'export PATH="$HOME/jextract/bin:$PATH"' \
    >> /home/vscode/.bashrc
