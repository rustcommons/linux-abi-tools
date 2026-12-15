# The digest fixes the compiler, preinstalled build tools and their filesystem.
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:556a4635245ff76819ef848bb2247bc8e79d4c0310bf78627f8fe4af6d39da37
ENV RUSTUP_TOOLCHAIN=nightly-2025-09-05 CARGO_BUILD_JOBS=2
RUN cargo install cargo-fuzz --locked --version 0.13.2
COPY . /src/linux-abi-tools
WORKDIR /src/linux-abi-tools
COPY .clusterfuzzlite/build.sh /src/build.sh
