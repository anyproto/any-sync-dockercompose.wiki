## Prerequisites

Install Docker and Docker Compose: https://docs.docker.com/compose/install

## Setup

```bash
git clone https://github.com/anyproto/any-sync-dockercompose.git
cd any-sync-dockercompose
cp .env.example .env
docker compose up -d
```

On first run, `docker compose up -d` generates configuration files in `etc/` and creates data storage in `storage/`.

> [!TIP]
> To use the latest compatible service versions instead of the pinned defaults, run `./update-versions.sh` or use  `make start`.

> [!NOTE]
> Windows users: see [Windows OS specifics](./Usage#windows-os-specifics) before proceeding.
