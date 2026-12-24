FROM mcr.microsoft.com/devcontainers/base:resolute

RUN apt-get update \
    && apt-get install -y shfmt libmkl-rt \
    && chmod a+x /usr/lib/x86_64-linux-gnu/libmkl_rt.so \
    && rm -rf /var/lib/apt/lists/*

USER vscode

RUN printf '\n%s\n' \
    'export MAVEN_REPOSITORY="$HOME/.m2/repository"' \
    'export LD_LIBRARY_PATH="/usr/lib/x86_64-linux-gnu"' \
    >> /home/vscode/.bashrc
