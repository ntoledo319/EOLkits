---
title: 'Lambda "invalid ELF header" after a Python runtime upgrade — build wheels for Linux, not your laptop'
canonical_url: https://eolkits.com/fix/lambda-python312-cryptography-glibc-al2023/
description: Upgraded a Lambda to python3.12 or 3.13 and got "Unable to import module ... invalid ELF header" from cryptography or pydantic_core? Your ZIP contains binaries built for the wrong OS or CPU. Here is the fix, per AWS docs.
tags: python, aws, lambda, serverless
---

You bump a function to `python3.12` or `python3.13`, rebuild the deployment ZIP, and the first invocation dies with something like:

```
[ERROR] Runtime.ImportModuleError: Unable to import module 'lambda_function':
/var/task/cryptography/hazmat/bindings/_rust.abi3.so: invalid ELF header
```

Your handler never ran. The failure is inside a compiled dependency. The same pattern shows up for other packages with native code, such as `pydantic_core`.

## What the error means

Lambda runs Linux, so native extension files (`.so`) must be ELF binaries built for Linux and for your function's CPU architecture. "Invalid ELF header" means the file isn't one. The typical cause is running `pip install --target package/` on a Mac or Windows machine. pip then downloads wheels for *your* OS, and the ZIP carries them to Lambda.

Runtime upgrades are when this tends to surface. Moving off `python3.9`/`python3.10` often means rebuilding the package, sometimes on a different machine, sometimes while switching to Graviton (`arm64`). AWS notes that Lambda's Python 3.12+ runtimes run on Amazon Linux 2023 (glibc 2.34), while 3.11 and earlier run on Amazon Linux 2.

Note that I'm only claiming the exact "invalid ELF header" string for the wrong-OS case, which is what the public bug reports show. A Linux binary built for the wrong CPU architecture can fail with different wording, so check the architecture even when the message differs.

## Fix: have pip download the right wheel

The AWS Lambda documentation on `.zip` packages with native libraries gives the supported approach. For Python 3.12 and later, use the `manylinux_2_28` platform tags:

```bash
# function architecture: x86_64
pip install \
  --platform manylinux_2_28_x86_64 \
  --target=package \
  --implementation cp \
  --python-version 3.12 \
  --only-binary=:all: --upgrade \
  cryptography

# function architecture: arm64
pip install \
  --platform manylinux_2_28_aarch64 \
  --target=package \
  --implementation cp \
  --python-version 3.12 \
  --only-binary=:all: --upgrade \
  cryptography
```

Set `--python-version` to your runtime (3.12, 3.13, ...). For Python 3.11 and earlier, AWS says to use `manylinux2014_x86_64` / `manylinux2014_aarch64` instead. Many older guides and answers only mention `manylinux2014`. AWS's current page notes that many packages have stopped publishing `manylinux2014` wheels in favour of `manylinux_2_28`, so for a 3.12+ runtime the older tag can leave you pinned to older package versions.

`--only-binary=:all:` matters: it makes pip fail loudly instead of compiling a source distribution on your laptop, which would produce the wrong binary again.

Container-based alternative: build inside the official Lambda base image, e.g. `public.ecr.aws/lambda/python:3.12`, with `--platform linux/amd64` or `linux/arm64` to match the function.

## Verify before you deploy

Check that the compiled files actually match your function's `Architectures` setting:

```bash
find package -name '*.so' | head
file $(find package -name '*.so' | head -3)
```

You want `ELF 64-bit LSB shared object` with `x86-64` or `ARM aarch64` matching the function. Compiled filenames often encode the platform too (for example `_pydantic_core.cpython-312-x86_64-linux-gnu.so`), which makes an x86_64/arm64 mismatch easy to spot.

Also confirm the function's architecture:

```bash
aws lambda get-function-configuration --function-name my-fn \
  --query '[Runtime,Architectures]'
```

## A safer rollout

Don't discover this in production. Publish a version, point a weighted alias at it, and watch the `Errors` metric before shifting all traffic. Import-time failures show up on the first cold starts.

## Sources

- AWS Lambda: [Working with .zip file archives for Python functions](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html) (native libraries and `--platform` tags)
- AWS Lambda: [Runtime deprecation schedule](https://docs.aws.amazon.com/lambda/latest/dg/runtime-support-policy.html)

---

Not sure which of your functions are on a runtime that's deprecated, or which dependencies will break on the way up? [Scan your account's Lambda functions and get a prioritized upgrade list](https://eolkits.com/scan).
