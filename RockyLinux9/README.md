# Custom Rocky Linux 9 Image

Standalone Rocky Linux 9 container image with OpenSSH server and common admin/diagnostic tools (`iputils`, `net-tools`, `iproute`, `procps-ng`, `sysstat`, `curl`, `wget`, `vim-minimal`, etc.).

## Build & Run (Docker)

```bash
cd RockyLinux9
docker build -t custom-rockylinux9 .
docker run -d --name rockylinux9 -p 2222:22 custom-rockylinux9
```

To override the default `root` password (`Aa12345678`) at build time:

```bash
docker build --build-arg ROOT_PASSWORD=YourPassword -t custom-rockylinux9 .
```

## Build & Run (Docker Compose)

```bash
cd RockyLinux9
docker compose up -d --build
```

## Connect via SSH

```bash
ssh root@127.0.0.1 -p 2222
```
