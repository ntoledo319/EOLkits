---
title: '"ModuleNotFoundError: No module named ''telnetlib''" — fixing the Python 3.13 Lambda cold-start crash'
canonical_url: https://eolkits.com/fix/python-no-module-named-telnetlib/
description: Moved a Lambda function to python3.13 and telnetlib is gone? It was removed in Python 3.13 under PEP 594. Here is how to find who imports it and the three ways to fix it.
tags: python, aws, lambda, serverless
---

Point a Lambda function at the `python3.13` runtime and the first cold start may fail with:

```
[ERROR] Runtime.ImportModuleError: Unable to import module 'lambda_function':
No module named 'telnetlib'
```

or, if the import happens inside a dependency:

```
ModuleNotFoundError: No module named 'telnetlib'
```

Nothing in your handler has run yet. The import fails while the module loads, so the function never gets as far as your own logic.

## Why telnetlib is gone

`telnetlib` was part of the Python standard library for decades. It was one of the modules deprecated in Python 3.11 under [PEP 594](https://peps.python.org/pep-0594/) (the "dead batteries" cleanup), and it was removed in Python 3.13. The [Python 3.13 "What's New"](https://docs.python.org/3/whatsnew/3.13.html) lists it among the removed modules and points to `telnetlib3`, `Exscript`, or the `standard-telnetlib` redistribution as replacements.

AWS Lambda's `python3.13` runtime ships the stock interpreter, so `import telnetlib` fails there. On `python3.12` the module still imports, which is why the break shows up exactly when you change the runtime identifier.

## Step 1: find who imports it

Telnet is rare in modern serverless code, so the importer is often a dependency or an old helper. Search your own code and your built package:

```bash
# Your own code
grep -rn 'import telnetlib\|from telnetlib' --include='*.py' .

# Your build directory (the folder you zip, or your layer)
grep -rln 'import telnetlib\|from telnetlib' ./package 2>/dev/null
```

If the hit is inside a third-party package, check that package's release notes for Python 3.13 support before writing any workaround of your own. Upgrading the dependency is usually the cleanest fix.

## Fix 1: the quick unblock — `standard-telnetlib`

[`standard-telnetlib`](https://pypi.org/project/standard-telnetlib/) on PyPI is a redistribution of the removed module (latest release 3.13.0, PSF license). Install it into your deployment package and `import telnetlib` works unchanged:

```bash
pip install standard-telnetlib -t ./package
```

Because it is a plain redistribution of the old code, you inherit the old module's limits. It is a good way to get a deploy green, not a long-term design.

## Fix 2: move to a maintained library

[`telnetlib3`](https://pypi.org/project/telnetlib3/) requires Python 3.9 or newer and offers an asyncio client and server. It also documents a blocking interface modeled after `telnetlib`. The asyncio client from its README looks like this:

```python
import asyncio
import telnetlib3

async def main():
    reader, writer = await telnetlib3.open_connection('device.example', 23)
    banner = await reader.read(1024)
    print(banner)

asyncio.run(main())
```

Inside Lambda, call `asyncio.run(...)` from your synchronous handler. Test against a real device or a staging target: Telnet servers differ in how they negotiate options, and a library swap can change prompt timing.

`Exscript` is the other replacement named in the Python docs, and is aimed at scripting network devices.

## Fix 3: stop using Telnet

If the device or service supports SSH, `paramiko` or `netmiko` are the usual replacements. Telnet sends credentials in clear text, so a runtime upgrade is a good moment to remove it.

## What about staying on python3.12?

It works as a bridge. According to the [AWS Lambda runtimes table](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html), `python3.12` is scheduled for deprecation on Oct 31, 2028, and `python3.13` on Jun 30, 2029. AWS says those dates are for planning and can change, so check the table before you rely on them. Pinning to 3.12 postpones the work, so treat it as a tested stopgap and not as the fix.

## Before you ship

- Re-run your test suite on Python 3.13 locally or in a container, not just on your laptop's default Python.
- `telnetlib` is rarely alone. If you hit one removed module, check for the others removed in 3.13 (`cgi`, `crypt`, `pipes`, `lib2to3`, `audioop`, and more) with the same grep.
- If you use native wheels, build them for the Lambda architecture of your function.

Want a list of every deprecated-runtime and removed-module issue across all your AWS functions, before the deadline instead of after the outage? Run the free scanner at **https://eolkits.com/scan**.
