FROM mcr.microsoft.com/devcontainers/base:resolute

RUN apt-get update \
    && apt-get install -y shfmt libmkl-rt \
    && rm -rf /var/lib/apt/lists/*

USER vscode

RUN printf '\n%s\n' 'export MAVEN_REPOSITORY="$HOME/.m2/repository"' >> /home/vscode/.bashrc
