FROM prairielearn/workspace-jupyterlab-base:latest
ARG CACHEBUST=2026-12-16-06-55-40

USER root
COPY install.sh requirements.txt /
RUN /bin/bash /install.sh

USER jovyan
