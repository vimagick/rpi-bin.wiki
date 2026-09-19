[![GitHub release](https://img.shields.io/github/tag/mikemoraned/blescan.svg?label=blescan&style=for-the-badge&logo=github)](https://github.com/mikemoraned/blescan/releases)

[![Build status](https://img.shields.io/github/actions/workflow/status/vimagick/rpi-bin/build-blescan.yaml?label=build&style=for-the-badge&logo=github)](https://github.com/vimagick/rpi-bin/actions/workflows/build-blescan.yaml)

```bash
$ wget https://github.com/mikemoraned/blescan/archive/refs/heads/main.zip
$ unzip main.zip
$ docker run --rm -v $PWD:/opt -it rust:slim-bookworm bash
>>> cd /opt/blescan-main/
>>> apt update
>>> apt install -y cmake libdbus-1-dev pkg-config
>>> cargo build --locked --release
>>> ./target/release/blescan --version
blescan-tui 0.6.0
>>> exit
```