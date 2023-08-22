ARG BASE_NOTEBOOK_IMAGE=ghcr.io/a2s-institute/docker-stacks/gpu-notebook:11.8.0-cudnn8-runtime-ubuntu22.04

FROM $BASE_NOTEBOOK_IMAGE

LABEL maintainer="b-it-bots <robotics@h-brs.de>"

USER root

RUN apt-get update && \
    apt-get install -y libxkbcommon0 libxkbcommon-x11-0 && \
    rm -rf /var/lib/apt/lists/*

USER $NB_USER

COPY requirements.txt /tmp/requirements.txt
RUN pip install --upgrade pip && \
    pip install --no-cache-dir -r /tmp/requirements.txt

USER root
RUN rm /tmp/requirements.txt

USER $NB_USER

EXPOSE 8888

# Configure container startup
ENTRYPOINT ["tini", "-g", "--"]
CMD ["start-notebook.sh"]
