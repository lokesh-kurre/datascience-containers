ARG UBUNTU_VERSION=22.04
ARG BUILD_TYPE=cpu

# =============================================================================================================
FROM ubuntu:${UBUNTU_VERSION} AS base

ARG UBUNTU_VERSION

LABEL org.opencontainers.image.title="AIML Golden Notebook Image"
LABEL org.opencontainers.image.vendor="AIML Platform"
LABEL org.opencontainers.image.base.os="ubuntu:${UBUNTU_VERSION}"
LABEL ai.platform.type="notebook"
LABEL ai.platform.type="vscode"
LABEL ai.platform.cuda.enabled="false"

ARG DEBIAN_FRONTEND=noninteractive

ENV TERM=xterm-256color
ENV SHELL=/bin/bash

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
    echo "path-exclude=/usr/share/man/*" > /etc/dpkg/dpkg.cfg.d/01_nodoc \
    && apt-get update && apt-get install -y --no-install-recommends \
    sudo ca-certificates openssl openssh-client curl wget git git-lfs fzf \
    vim nano tmux bash bash-completion gnupg gpg locales lsb-release tzdata \
    tini telnet traceroute net-tools iputils-ping procps dnsutils lsof strace \
    binutils tree jq less rsync sed xxd zip unzip tar gzip bzip2 xz-utils p7zip-full \
    make cmake pkg-config fuse docker-cli gettext nginx s3fs \
    termtris ttyd ripgrep file acl psmisc socat apt-utils apt-transport-https \
    iproute2 iptables nftables nmap tcpdump whois netcat-openbsd mtr-tiny \
    unrar perl inotify-tools mold clang llvm lld htop nvtop numactl linux-tools-common linux-tools-generic graphviz  \
    libgraphviz-dev libhdf5-dev libsndfile1 libsox-dev sox libopenmpi-dev openmpi-bin \
    libgl1 libglib2.0-0 libgomp1 libquadmath0 libstdc++6 libgcc-s1 libopenblas0 liblapack3 libjpeg-turbo8 libpng16-16 \
    ffmpeg libsm6 libxext6 libxrender1 libfontconfig1 libfreetype6 libffi8 libssl3 \
    autotools-dev gdb libc6-dbg gfortran libboost-all-dev libeigen3-dev \
    libicu-dev zlib1g-dev pciutils libffi-dev libssl-dev \
    build-essential gcc g++ ninja-build \
    ccache patchelf quilt trash-cli \
    libopenblas-dev liblapack-dev libnuma-dev libuv1-dev \
    protobuf-compiler libprotobuf-dev pybind11-dev swig \
    libjpeg-dev libpng-dev \
    libjemalloc-dev \
    && locale-gen en_US.UTF-8

ENV TZ=Asia/Kolkata
RUN ln -fs /usr/share/zoneinfo/${TZ} /etc/localtime && \
    echo "${TZ}" > /etc/timezone

RUN git lfs install

RUN curl -L https://dl.k8s.io/release/v1.36.1/bin/linux/amd64/kubectl \
    -o /usr/local/bin/kubectl && chmod +x /usr/local/bin/kubectl \
    && update-alternatives --install /usr/local/bin/k k /usr/local/bin/kubectl 1 \
    && wget https://github.com/kelseyhightower/confd/releases/download/v0.16.0/confd-0.16.0-linux-amd64 -O /usr/local/bin/confd && chmod +x /usr/local/bin/confd

ADD https://github.com/just-containers/s6-overlay/releases/latest/download/s6-overlay-noarch.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-noarch.tar.xz
ADD https://github.com/just-containers/s6-overlay/releases/latest/download/s6-overlay-x86_64.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-x86_64.tar.xz

ENTRYPOINT [ "/usr/bin/tini", "--" ]

CMD [ "/bin/bash" ]

# =============================================================================================================
FROM base AS cuda-builder

ARG UBUNTU_VERSION
ARG CUDA_MAJOR
ARG CUDA_MINOR
ARG CUDA_VERSION=${CUDA_MAJOR}.${CUDA_MINOR}
ARG CUDA_PKG_VERSION=${CUDA_MAJOR}-${CUDA_MINOR}

USER root

RUN UBUNTU_TAG="ubuntu$(echo ${UBUNTU_VERSION} | tr -d '.')" \
    && ARCH="$(uname -m | sed 's/aarch64/sbsa/')" \
    && wget -q "https://developer.download.nvidia.com/compute/cuda/repos/${UBUNTU_TAG}/${ARCH}/cuda-keyring_1.1-1_all.deb" \
       -O /tmp/cuda-keyring.deb \
    && dpkg -i /tmp/cuda-keyring.deb \
    && rm /tmp/cuda-keyring.deb

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
    apt-get update \
    && NCCL_VER=$(apt-cache madison libnccl-dev | awk -v ver="+cuda${CUDA_VERSION}" 'index($3, ver) > 0 {print $3; exit}') \
    && if [ -z "${NCCL_VER}" ]; then \
        NCCL_VER=$(apt-cache madison libnccl-dev | awk -v ver="+cuda${CUDA_MAJOR}" 'index($3, ver) > 0 {print $3; exit}'); \
    fi \
    && CUDA_PACKAGES="\
    cuda-minimal-build-${CUDA_PKG_VERSION} \
    cuda-cudart-dev-${CUDA_PKG_VERSION} \
    cuda-nvrtc-dev-${CUDA_PKG_VERSION} \
    cuda-nvml-dev-${CUDA_PKG_VERSION} \
    libcublas-dev-${CUDA_PKG_VERSION} \
    libcusparse-dev-${CUDA_PKG_VERSION} \
    libcurand-dev-${CUDA_PKG_VERSION} \
    libcusolver-dev-${CUDA_PKG_VERSION} \
    libcufft-dev-${CUDA_PKG_VERSION} \
    libnccl2=${NCCL_VER} \
    libnccl-dev=${NCCL_VER}" \
    && if [ "${CUDA_MAJOR}" -ge 12 ]; then \
        CUDA_PACKAGES="${CUDA_PACKAGES} \
            cuda-cupti-dev-${CUDA_PKG_VERSION} \
            libcudnn9-dev-cuda-${CUDA_MAJOR} \
            libcudnn9-headers-cuda-${CUDA_MAJOR} \
            libnvjitlink-dev-${CUDA_PKG_VERSION}"; \
    else \
        CUDA_PACKAGES="${CUDA_PACKAGES} \
            cuda-command-line-tools-${CUDA_PKG_VERSION} \
            libcudnn9-dev-cuda-11 \
            libcudnn9-headers-cuda-11"; \
    fi \
    && apt-get install -y --no-install-recommends ${CUDA_PACKAGES} \
    && apt-mark hold $(echo "${CUDA_PACKAGES}" | sed 's/=[^ ]*//g')

# =============================================================================================================
FROM base AS base-python

ARG PYTHON_VERSION=3.11

LABEL org.opencontainers.image.python.version=${PYTHON_VERSION}

RUN groupdel "$(getent group 1000 | cut -d: -f1)" 2>/dev/null || true \
    && userdel -r "$(getent passwd 1000 | cut -d: -f1)" 2>/dev/null || true \
    && groupadd -g 1000 shared \
    && useradd -m -d /home/jovyan -u 1000 -g shared -G root --shell /bin/bash jovyan \
    && echo "jovyan ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/jovyan \
    && chmod 0440 /etc/sudoers.d/jovyan

# Fixing permissions for shared volumes and directories
RUN install -g shared -m 2775 -d /var/run/shared /opt /opt/share \
    && setfacl -m d:g:shared:rwx /opt /var/run/shared

RUN curl -Ls https://astral.sh/uv/install.sh |  \
    UV_INSTALL_DIR=/usr/local/bin bash

ENV PATH=/opt/bin:$PATH \
    UV_PYTHON_INSTALL_DIR=/opt/share/uv/python \
    UV_PYTHON_BIN_DIR=/opt/bin

RUN for v in $(seq 8 14); do \
    uv python install "3.${v}" || true; \
    done

USER jovyan

ENV VIRTUAL_ENV_DISABLE_PROMPT=1 \
    PYTHON_VERSION=${PYTHON_VERSION} \
    UV_LINK_MODE=copy \
    UV_HTTP_CONNECT_TIMEOUT=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONFAULTHANDLER=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    TF_CPP_MIN_LOG_LEVEL=2

RUN --mount=type=cache,target=/tmp/uv-cache-jovyan,uid=1000,gid=1000 \
    DEPS="opencv-python-headless==0 opencv-contrib-python==0 opencv-python==0" \
    && VIRTUAL_ENV=/opt/venv uv venv /opt/venv --python "${PYTHON_VERSION}" \
    && touch /opt/venv/pinned \
    && printf '%s\n' ${DEPS} >> /opt/venv/pinned \
    && chmod 0644 /opt/venv/pinned \
    && UV_CACHE_DIR=/tmp/uv-cache-jovyan UV_CONSTRAINT=/opt/venv/pinned VIRTUAL_ENV=/opt/venv uv pip install \
    pip \
    isort \
    ipykernel

CMD [ "/bin/bash", "--login" ]


# =============================================================================================================
FROM base-python AS vscodeserver-assets

ARG VSCODE_VERSION

ENV VSCODE_VERSION=${VSCODE_VERSION}

RUN install -d /opt/vscode-data/ /opt/vscode-web-server/ \
    && wget -qO /opt/vscode-data/web_server_${VSCODE_VERSION}.tar.gz https://update.code.visualstudio.com/${VSCODE_VERSION}/server-linux-x64-web/stable \
    && tar -xzf /opt/vscode-data/web_server_${VSCODE_VERSION}.tar.gz -C /opt/vscode-web-server/ --strip-components=1 \
    && wget -qO /opt/vscode-data/server_${VSCODE_VERSION}.tar.gz https://update.code.visualstudio.com/${VSCODE_VERSION}/server-linux-x64/stable \
    && sudo update-alternatives --install /usr/local/bin/code-server code-server /opt/vscode-web-server/bin/code-server 1

COPY dists/vscode-web/vscode-extensions.txt /opt/vscode-data/extensions.list
RUN xargs -a /opt/vscode-data/extensions.list -I {} sh -c 'code-server --install-extension {} --extensions-dir /opt/vscode-data/extensions/ || true'


# =============================================================================================================
FROM base-python AS base-python-codeserver-jupyter

COPY --from=vscodeserver-assets --chown=jovyan:shared /opt/vscode-data/ /opt/vscode-data/
COPY --from=vscodeserver-assets --chown=jovyan:shared /opt/vscode-web-server/ /opt/vscode-web-server/

RUN --mount=type=cache,target=/tmp/uv-cache-jovyan,uid=1000,gid=1000  \
    DEPS="setuptools[core]<81.0.0 build wheel pip" \
    && UV_CACHE_DIR=/tmp/uv-cache-jovyan VIRTUAL_ENV=/opt/venv uv pip install ${DEPS} \
    && printf '%s\n' ${DEPS} >> /opt/venv/pinned

COPY dists/vscode-web/notebook-extensions.txt /opt/notebook-data/extensions.list
COPY dists/vscode-web/python-executables.txt /opt/notebook-data/python-executables.list
RUN --mount=type=cache,target=/tmp/uv-cache-jovyan,uid=1000,gid=1000  \
    DEPS="notebook==6.5.7" \
    && UV_CACHE_DIR=/tmp/uv-cache-jovyan UV_CONSTRAINT=/opt/venv/pinned VIRTUAL_ENV=/opt/venv \
    uv pip install --no-build-isolation \
    ${DEPS} ipywidgets widgetsnbextension jupyter_contrib_nbextensions  \
    git+https://github.com/Jupyter-contrib/jupyter_contrib_core/@master \
    && VIRTUAL_ENV=/opt/venv uv run jupyter nbextension install --py jupyter_nbextensions_configurator --sys-prefix \
    && VIRTUAL_ENV=/opt/venv uv run jupyter contrib nbextension install --sys-prefix \
    && xargs -a /opt/notebook-data/extensions.list -I {} sh -c 'VIRTUAL_ENV=/opt/venv uv run jupyter nbextension enable {} --sys-prefix || true' \
    && xargs -a /opt/notebook-data/python-executables.list -I {} sh -c 'sudo update-alternatives --install /usr/local/bin/{} {} /opt/venv/bin/{} 1 || true' \
    && CLAUDE_BIN=$(ls -1 /opt/vscode-data/extensions/anthropic.claude-code-*-linux-x64/resources/native-binary/claude 2>/dev/null | sort -V | tail -n 1) \
    && [ -n "$CLAUDE_BIN" ] && sudo update-alternatives --install /usr/local/bin/claude claude "$CLAUDE_BIN" 1 || true \
    && { [ -z "${DEPS}" ] || printf '%s\n' ${DEPS} >> /opt/venv/pinned; }

# =============================================================================================================
FROM base-python-codeserver-jupyter AS base-python-codeserver-jupyter-cpu

USER root

COPY rootfs/ /

RUN getfacl /opt \
    && install -g shared -m 2775 -d /var/run/shared /opt /opt/share \
    && setfacl -m d:g:shared:rwx /opt /var/run/shared \
    && getfacl /opt

RUN --mount=type=cache,target=/tmp/uv-cache-root echo "-c /opt/requirements/00-constraints.txt" >> /opt/venv/pinned \
    && UV_CACHE_DIR=/tmp/uv-cache-root UV_CONSTRAINT=/opt/venv/pinned VIRTUAL_ENV=/opt/venv uv pip install --no-build-isolation \
    -r /opt/requirements/00-general-requirements.txt -r /opt/requirements/01-cpu-requirements.txt \
    && xargs -a /opt/notebook-data/python-executables.list -I {} sh -c 'update-alternatives --install /usr/local/bin/{} {} /opt/venv/bin/{} 1 || true' \
    && update-alternatives --install /usr/local/bin/code-server code-server /opt/vscode-web-server/bin/code-server 1

RUN find /home/jovyan /root -mindepth 1 -maxdepth 1 -exec rm -rf -- {} +

RUN find /etc/cont-init.d/ /etc/services.d/ -type f -exec chmod +x {} +

ENV S6_KEEP_ENV=1

ENTRYPOINT ["/init"]

HEALTHCHECK --interval=30s --timeout=5s --start-period=40s --retries=3 \
    CMD curl --insecure -fsSL "http://127.0.0.1:8080/health" || exit 1


# =============================================================================================================
FROM base-python-codeserver-jupyter-cpu AS base-python-codeserver-jupyter-gpu

ARG CUDA_MAJOR
ARG CUDA_MINOR
ARG CUDA_VERSION=${CUDA_MAJOR}.${CUDA_MINOR}

COPY --from=cuda-builder --chown=jovyan:shared /usr/local/cuda-${CUDA_VERSION} /usr/local/cuda-${CUDA_VERSION}
COPY --from=cuda-builder --chown=jovyan:shared /usr/include/*cudnn*.h /usr/include/*nccl*.h /usr/include/
COPY --from=cuda-builder --chown=jovyan:shared /usr/include/x86_64-linux-gnu/cudnn*.h /usr/include/x86_64-linux-gnu/
COPY --from=cuda-builder --chown=jovyan:shared /usr/lib/x86_64-linux-gnu/libcudnn* /usr/lib/x86_64-linux-gnu/libnccl* /usr/lib/x86_64-linux-gnu/

RUN ln -sfn /usr/local/cuda-${CUDA_VERSION} /usr/local/cuda && \
    ln -sfn /usr/local/cuda-${CUDA_VERSION} /usr/local/cuda-${CUDA_MAJOR} && \
    ldconfig

ENV CUDA_HOME=/usr/local/cuda
ENV PATH=${CUDA_HOME}/bin:${PATH}
ENV CUDAToolkit_ROOT=/usr/local/cuda

ENV LD_LIBRARY_PATH=${CUDA_HOME}/lib64:${CUDA_HOME}/targets/x86_64-linux/lib/stubs${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
ENV LIBRARY_PATH=${CUDA_HOME}/targets/x86_64-linux/lib/stubs${LIBRARY_PATH:+:${LIBRARY_PATH}}

RUN nvcc --version && \
    EXTRA_LIBS="" && \
    if [ "${CUDA_MAJOR}" -ge 12 ]; then EXTRA_LIBS="-lnvJitLink"; fi && \
    printf "%s\n" \
    "#include <cuda.h>" \
    "#include <cuda_runtime.h>" \
    "#include <cublas_v2.h>" \
    "#include <cusolverDn.h>" \
    "#include <cusparse.h>" \
    "#include <curand.h>" \
    "#include <cufft.h>" \
    "#include <nvrtc.h>" \
    "#include <cudnn.h>" \
    "#include <nccl.h>" \
    "int main() { return 0; }" \
    > /tmp/test_compilation.cu \
    && nvcc -x cu /tmp/test_compilation.cu -o /tmp/test_compilation \
    -lcublas -lcusolver -lcusparse -lcurand -lcufft -lnvrtc -lcudnn -lnccl ${EXTRA_LIBS} \
    && rm -f /tmp/test_compilation.cu /tmp/test_compilation

ENV NVIDIA_VISIBLE_DEVICES=all
ENV NVIDIA_DRIVER_CAPABILITIES=compute,utility

LABEL ai.platform.cuda.enabled="true" \
    ai.platform.cuda.version="${CUDA_VERSION}" \
    ai.platform.cuda.mode="compile-only" \
    ai.platform.cuda.components="nvcc,headers,nvrtc,nvml,cudnn,nccl,cufft,cupti"

# =============================================================================================================
FROM base-python-codeserver-jupyter-${BUILD_TYPE} AS final

ARG GIT_REPO
ARG GIT_COMMIT
ARG BUILD_DATE
ARG VERSION
ARG BUILD_TYPE

LABEL org.opencontainers.image.source="${GIT_REPO}" \
    org.opencontainers.image.revision="${GIT_COMMIT}" \
    org.opencontainers.image.created="${BUILD_DATE}" \
    org.opencontainers.image.version="${VERSION}" \
    ai.platform.variant="${BUILD_TYPE}" 
