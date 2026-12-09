FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt update && apt install -y --no-install-recommends \
    locales \
    ca-certificates \
    git \
    openssh-client \
    gnupg2 \
    pylint \
    python3 \
    python3-pip \
    python3-tk \
    python3-pytest \
    python3-coverage \
    python3-venv \
    graphviz

#ADD requirements.txt /tmp/requirements.txt
#RUN pip install -r /tmp/requirements.txt
#RUN rm /tmp/requirements.txt
#
#ADD doc/requirements.txt /tmp/requirements.txt
#RUN pip install -r /tmp/requirements.txt
#RUN rm /tmp/requirements.txt
