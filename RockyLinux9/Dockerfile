FROM rockylinux:9

ARG ROOT_PASSWORD=Aa12345678

ENV LANG=en_US.UTF-8 \
    TZ=Asia/Hong_Kong

RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# Install EPEL, system diagnostic/admin utilities, and OpenSSH
RUN dnf install -y epel-release && \
    dnf install -y --allowerasing \
        iputils \
        net-tools \
        iproute \
        procps-ng \
        sysstat \
        curl \
        wget \
        tar \
        gzip \
        unzip \
        which \
        vim-minimal \
        less \
        openssh-server \
        openssh-clients && \
    dnf clean all

# Configure SSH host keys and root password login
RUN ssh-keygen -A && \
    echo "root:${ROOT_PASSWORD}" | chpasswd && \
    mkdir -p /etc/ssh/sshd_config.d && \
    printf "PermitRootLogin yes\nPasswordAuthentication yes\n" > /etc/ssh/sshd_config.d/00-custom.conf && \
    sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config && \
    sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]
