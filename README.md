name: Build NRO beta
on: workflow_dispatch

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Pasang compiler ARM
        run: |
          sudo apt-get update
          sudo apt-get install -y gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi
      - name: Pasang Rust nightly
        run: |
          rustup toolchain install nightly --component rust-src
          rustup default nightly
      - name: Pasang cargo-forge
        run: cargo install cargo-mhgu-forge
      - name: Buat dan build plugin
        run: |
          cargo forge new beta-test
          cd beta-test
          cargo forge build --release
      - name: Simpan hasil
        uses: actions/upload-artifact@v4
        with:
          name: beta-test
          path: |
            beta-test/**/*.nro
            beta-test/src/**
            beta-test/Cargo.toml
          if-no-files-found: error
