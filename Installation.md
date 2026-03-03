## Prerequisites

Install Docker and Docker Compose: https://docs.docker.com/compose/install

## Setup

```bash
git clone https://github.com/anyproto/any-sync-dockercompose.git
cd any-sync-dockercompose
make start
```

At the first run, `make start` will automatically generate configuration files in `etc/` and create data storage in `storage/`.

> [!NOTE]
> Windows users: see [Windows OS specifics](./Usage#windows-os-specifics) before proceeding.
