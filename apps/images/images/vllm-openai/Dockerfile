FROM vllm/vllm-openai:latest


# Keep the CUDA stack that upstream vLLM was built and tested with
RUN dpkg -l 'cuda*' | awk '/^ii/ {print $2}' | xargs -r apt-mark hold

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
    && update-ca-certificates

ARG USER_UID=999
ARG USER_GID=$USER_UID

WORKDIR /app

# The base image already uses GID 999 (systemd-journal), hence -o
RUN groupadd -o -r -g $USER_UID appuser \
    && useradd -r -u $USER_UID -g $USER_GID -d /app -s /usr/sbin/nologin appuser \
    && chown -R $USER_UID:$USER_GID /app

RUN mkdir -p /app/home && chown -R $USER_UID:$USER_GID /app

# Fix ownership and permissions of the nv_internal directory
# (the Python version in the path follows the upstream base image)
RUN dir="$(echo /usr/local/lib/python3.*/dist-packages/flashinfer/data/csrc/nv_internal)" && \
    chown -R $USER_UID:0 "$dir" && \
    chmod -R g+rwX "$dir" && \
    find "$dir" -type d -exec chmod g+ws {} \;

EXPOSE 8001
USER $USER_UID:$USER_GID