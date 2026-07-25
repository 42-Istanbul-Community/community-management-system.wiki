### Prerequisites

- Docker
- Docker Compose

### Installation

Notes:
- Change DATA_DIR on .env
- Replace your own passwords with your strong passwords on secrets.

```bash
git clone git@github.com:42-Istanbul-Community/community-management-system.git
cd community-management-system
find . -type f -name ".env.example" -exec sh -c 'cp "$1" "${1%.example}"' _ {} \;
cd secrets
find . -type f -name "*.example" -exec bash -c 'cp "$1" "${1%.example}.txt"' _ {} \;
cd ..
```

### Run

```bash
make
```

### Stop

```bash
make down
```