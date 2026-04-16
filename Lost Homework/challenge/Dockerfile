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

# Create ssh runtime dir
RUN mkdir -p /var/run/sshd

# Create student user with home set to /home
RUN useradd -d /home -s /bin/bash student

# Empty password for student so they can just press Enter
RUN passwd -d student

# Copy the full challenge home structure
COPY home/ /home/

# Let student access everything inside /home
RUN chown -R student:student /home && \
    chmod -R u+rwX /home && \
    chmod -R o+rX /home

# Start SSH sessions in /home
RUN echo 'cd /home' >> /etc/profile && \
    echo 'cd /home' >> /root/.profile || true

# SSH config
RUN sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
    sed -i 's/^#\?PermitEmptyPasswords.*/PermitEmptyPasswords yes/' /etc/ssh/sshd_config && \
    sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config && \
    bash -c 'grep -q "^AllowUsers" /etc/ssh/sshd_config && \
    sed -i "s/^AllowUsers.*/AllowUsers student/" /etc/ssh/sshd_config || \
    echo "AllowUsers student" >> /etc/ssh/sshd_config'

WORKDIR /home

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D", "-e"]