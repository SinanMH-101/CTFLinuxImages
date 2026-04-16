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
    unzip \
    && rm -rf /var/lib/apt/lists/*

# Create SSH runtime directory
RUN mkdir -p /var/run/sshd

# Create student user and make /home their login directory
RUN useradd -d /home -s /bin/bash student

# Empty password so students can just press Enter
RUN passwd -d student

# Copy challenge files into /home
COPY home/ /home/

# Let student access everything in /home
RUN chown -R student:student /home && \
    chmod -R u+rwX /home && \
    chmod -R o+rX /home

# Start SSH sessions in /home
RUN echo 'cd /home' >> /etc/profile

# SSH configuration
RUN sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
    sed -i 's/^#\?PermitEmptyPasswords.*/PermitEmptyPasswords yes/' /etc/ssh/sshd_config && \
    sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config && \
    sed -i 's/^#\?PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config && \
    bash -c 'grep -q "^AllowUsers" /etc/ssh/sshd_config && \
    sed -i "s/^AllowUsers.*/AllowUsers student/" /etc/ssh/sshd_config || \
    echo "AllowUsers student" >> /etc/ssh/sshd_config'

WORKDIR /home

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D", "-e"]