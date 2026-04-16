FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    openssh-server \
    sudo \
    bash \
    coreutils \
    findutils \
    grep \
    less \
    nano \
    vim \
    procps \
    iproute2 \
    net-tools \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /var/run/sshd

RUN useradd -d /home -s /bin/bash student
RUN passwd -d student

COPY home/ /home/

RUN chown -R student:student /home && \
    chmod -R u+rwX /home && \
    chmod -R o+rX /home

RUN echo 'cd /home' >> /etc/profile

RUN sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
    sed -i 's/^#\?PermitEmptyPasswords.*/PermitEmptyPasswords yes/' /etc/ssh/sshd_config && \
    sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config && \
    bash -c 'grep -q "^AllowUsers" /etc/ssh/sshd_config && \
    sed -i "s/^AllowUsers.*/AllowUsers student/" /etc/ssh/sshd_config || \
    echo "AllowUsers student" >> /etc/ssh/sshd_config'

WORKDIR /home

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D", "-e"]
