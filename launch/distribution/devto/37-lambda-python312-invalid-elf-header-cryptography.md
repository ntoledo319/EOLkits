---
title: '"Runtime.ImportModuleError: invalid ELF header" — why your cryptography wheel crashes on Lambda python3.12'
canonical_url: https://eolkits.com/fix/lambda-python312-cryptography-glibc-al2023/
description: Upgrading a Lambda function to python3.12 or python3.13 and seeing "invalid ELF header (_rust.abi3.so)"? The wheel was built on macOS or the wrong CPU architecture. Here's how to build it correctly for AL2023.
tags: python, aws, lambda, serverless
---

Switch a Lambda function to `python3.12` and you may hit this in CloudWatch Logs on the first cold start:

```
[ERROR] Runtime.ImportModuleError: Unable to import module 'lambda_function':
invalid ELF header
```

For packages with Rust-compiled extensions — `cryptography`, `pydantic-core`, `orjson` — the message is more specific:

```
[ERROR] Runtime.ImportModuleError: Unable to import module 'lambda_function':
invalid ELF header (_rust.abi3.so)
```

The dependency installs cleanly on a local machine and passes local tests. It breaks only at Lambda cold start. Here's why, and the two commands that fix it.

## Why this happens

Python 3.12 and later Lambda runtimes run on **Amazon Linux 2023 (AL2023)**. The runtimes you're upgrading from — python3.9, python3.10, python3.11 — run on **Amazon Linux 2 (AL2)**.

Upgrading the runtime string changes more than the Python version: it also changes the underlying operating system. That matters for compiled packages.

If you ran `pip install -t package/` on a **Mac**, the `.so` files inside the deployment ZIP are **Mach-O binaries** — the native binary format for macOS. Lambda is an x86_64 or arm64 Linux environment. When it tries to load a Mach-O shared library, it fails with "invalid ELF header" because ELF is the Linux binary format and Mach-O is not ELF.

The same crash happens if you build on **x86_64** and deploy to an **arm64 (Graviton2)** function, or vice versa: the architectures are incompatible.

The packages most commonly hit by this: `cryptography`, `pydantic-core`, `orjson`, `numpy`, `grpcio`, and `psycopg2-binary`. All include compiled C or Rust extensions.

## Confirm what you actually packaged

Before deploying, inspect the `.so` files inside your ZIP:

```bash
unzip -o my_deployment_package.zip -d /tmp/pkg_check
file /tmp/pkg_check/**/*.so
```

You want:

```
/tmp/pkg_check/cryptography/hazmat/bindings/_rust.abi3.so:
  ELF 64-bit LSB shared object, x86-64, version 1 (SYSV)
```

If you see `Mach-O 64-bit` or `PE32+ executable (DLL)`, the wheel was built on the wrong platform.

## Fix 1: Build inside the official Lambda container (recommended)

```bash
# x86_64 functions
docker run --rm --platform linux/amd64 \
  -v "$PWD":/work \
  public.ecr.aws/lambda/python:3.12 \
  pip install -r /work/requirements.txt -t /work/package

# arm64 / Graviton functions
docker run --rm --platform linux/arm64 \
  -v "$PWD":/work \
  public.ecr.aws/lambda/python:3.12 \
  pip install -r /work/requirements.txt -t /work/package
```

This runs `pip install` inside the exact OS Lambda uses. The resulting `.so` files are AL2023 ELF binaries linked against glibc 2.34.

Re-run the `file` check on the resulting `package/` directory before zipping.

## Fix 2: Use pip platform flags (no Docker required)

For Python 3.12 and later (AL2023), use `manylinux_2_28`:

```bash
# x86_64
pip install \
  --platform manylinux_2_28_x86_64 \
  --target ./package \
  --implementation cp \
  --python-version 3.12 \
  --only-binary=:all: \
  cryptography pydantic-core orjson

# arm64 / Graviton
pip install \
  --platform manylinux_2_28_aarch64 \
  --target ./package \
  --implementation cp \
  --python-version 3.12 \
  --only-binary=:all: \
  cryptography pydantic-core orjson
```

> **Platform tag note:** Earlier guidance used `manylinux2014` for AL2-based runtimes (python3.9–3.11). For python3.12 and later, AWS recommends `manylinux_2_28` — AL2023 ships glibc 2.34, which is compatible with the `manylinux_2_28` minimum of glibc 2.28. Many packages including `cryptography` have stopped publishing `manylinux2014` wheels for recent versions, so this is not just a preference.

## Pin to versions that ship prebuilt wheels

If you can't change the build process right away, pin to versions that publish `cp312` manylinux wheels — no Rust compilation required:

- `cryptography>=41.0.5` — ships `cp312-cp312-manylinux_2_28_x86_64.whl`
- `pydantic>=2.5` — ships `cp312-cp312-manylinux_2_28_x86_64.whl` via `pydantic-core`

Verify before deploying:

```bash
pip download \
  --platform manylinux_2_28_x86_64 \
  --implementation cp \
  --python-version 3.12 \
  --only-binary=:all: \
  cryptography
ls *.whl
# Should show: cryptography-...-cp312-cp312-manylinux_2_28_x86_64.whl
```

## Checklist before deploying

- [ ] All `.so` files in the ZIP are `ELF 64-bit LSB shared object` (confirmed with `file`)
- [ ] Architecture matches the function's `Architectures` setting (`x86_64` or `arm64`)
- [ ] Package was built with `manylinux_2_28` for python3.12+, or inside `public.ecr.aws/lambda/python:3.12`
- [ ] No local `pip install -t` from a macOS or Windows machine is in the ZIP

---

Scan your Lambda functions and check which are still on deprecated Python runtimes at **[eolkits.com/scan](https://eolkits.com/scan)** — it's free and runs in the browser.
