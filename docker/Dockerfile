# Dockerfile

FROM egorpristanskiy/ci_base:latest

ARG USERNAME
ARG USER
ARG USER_UID
ARG USER_GID

RUN userdel -r ubuntu || true

RUN mkdir -p /etc/sudoers.d && \
    groupadd -g $USER_GID -o $USERNAME && \
    useradd --uid $USER_UID --gid $USER_GID --shell /bin/bash -m $USERNAME && \
    echo "$USERNAME ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME && \
    chmod 0440 /etc/sudoers.d/$USERNAME

RUN apt-get update && apt-get install -y --no-install-recommends \
    sudo \
    openssh-client \
    vim \
    zsh \
    wget \
    git \
    gdb \
    language-pack-en \
    # Required for plantUML render
    default-jre \
    graphviz \
    && apt-get clean && rm -rf /var/lib/apt/lists/* && \
    update-locale

USER $USERNAME
WORKDIR /home/$USERNAME

RUN git clone --depth=1 https://github.com/ohmyzsh/ohmyzsh.git .oh-my-zsh && \
    git clone --depth=1 https://github.com/zsh-users/zsh-autosuggestions.git \
        .oh-my-zsh/custom/plugins/zsh-autosuggestions && \
    git clone --depth=1 https://github.com/zsh-users/zsh-syntax-highlighting.git \
        .oh-my-zsh/custom/plugins/zsh-syntax-highlighting

WORKDIR /home/$USERNAME/.conan2/profiles
COPY conanprofile default

WORKDIR /home/$USERNAME
COPY --chown=${USER_UID}:${USER_GID} .zshrc .zshrc

ENTRYPOINT ["/bin/zsh"]
CMD []
