<p align="center">
  <img src="docs/assets/readme-banner.svg" alt="Generated banner showing the repository name embedded-cli-playground" width="480">
</p>

# embedded-cli-playground

An embedded Rust playground for an STM32F303 board, based on the knurling-rs app-template with probe-rs and defmt.

## Install

Install flip-link, probe-rs with its command-line feature, and optionally cargo-generate with cargo install. Add the Cortex-M4F target with rustup.

## Usage

Run an example firmware binary with `cargo rb <name>`, which flashes the board through probe-rs and prints defmt logs. The runner is preconfigured for the STM32F303VCTx chip with a local chip description file.

## Scope

Included: the template-derived project with a cargo runner and linker settings, a custom chip description for probe-rs, editor settings for rust-analyzer and the probe-rs debugger, firmware sources and integration tests, and the template README text.

Not included: the local embedded-cli dependency referenced by the manifest, which is missing from the repository, so a fresh build will fail until it is restored.

## Development

Rust edition 2021 on thumbv7em-none-eabihf, using cortex-m, cortex-m-rt, defmt, defmt-rtt, panic-probe, stm32f3xx-hal, ufmt and defmt-test. The crate is named playground. Debug builds use size optimization.

## License

Licensed under either the Apache License or the MIT License, at your option.
