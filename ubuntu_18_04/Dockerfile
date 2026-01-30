#Download base image ubuntu 18.04
FROM ubuntu:18.04

LABEL version="0.1"
LABEL description="Ubuntu 18.03 Docker Image"

# Disable Prompt During Packages Installation
ARG DEBIAN_FRONTEND=noninteractive

# Update Ubuntu Software repository
RUN apt update

RUN apt install -y \
  gcc-msp430 \
  mspdebug \
  cmake \
  build-essential \
  vim

RUN adduser --disabled-password --gecos '' docker && \
  usermod -aG sudo docker && \
  echo "vivado ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers

