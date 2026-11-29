---
title: '"[AWS Lambda] End of support for .NET 8 (dotnet8) runtime" — migrating to .NET 10'
canonical_url: https://eolkits.com/fix/lambda-dotnet8-runtime-deprecated/
description: AWS deprecated the dotnet8 Lambda runtime on November 10, 2026. Here is what changed, the key dates before functions are blocked, and a step-by-step migration to dotnet10.
tags: dotnet, aws, lambda, serverless
---

If you use AWS Health, you've probably seen this notification land recently:

```
[AWS Lambda] End of support for .NET 8 (dotnet8) runtime in AWS Lambda
```

The dotnet8 Lambda runtime reached end of support on **November 10, 2026**. AWS stopped applying security patches and runtime updates to it on that date. Existing functions still invoke normally — but the clock is now running on two hard blocks.

## The key dates

| Event | Date |
|---|---|
| Deprecation (patches stop) | **November 10, 2026** ✅ already passed |
| Block: creating new dotnet8 functions | **July 29, 2027** |
| Block: updating existing dotnet8 functions | **August 31, 2027** |

The update block is the one that hurts most. After August 31, 2027, any `aws lambda update-function-code`, `sam deploy`, CDK deploy, or Terraform apply targeting a dotnet8 function will be rejected. That includes hotfixes at 2 AM.

## The good news: no OS migration required

Every Python 3.9 / 3.10 migration post you've read this year included an Amazon Linux 2 → Amazon Linux 2023 jump, which changed glibc and broke native packages. **dotnet8 → dotnet10 does not have this problem.** Both runtimes run on Amazon Linux 2023. The base OS, glibc version, and package environment are identical. If your functions compiled and ran on dotnet8, they will almost certainly compile cleanly on dotnet10.

## Step 1: Find your dotnet8 functions

Across all relevant regions:

```bash
aws lambda list-functions \
  --query "Functions[?Runtime=='dotnet8'].[FunctionName,Architectures]" \
  --output table
```

Repeat with `--region <region>` for every region where you operate. Cross-reference against your IaC files — the CLI shows what's deployed; IaC shows what will be deployed next.

## Step 2: Update the target framework

In every Lambda project's `.csproj`:

```xml
<!-- Before -->
<TargetFramework>net8.0</TargetFramework>

<!-- After -->
<TargetFramework>net10.0</TargetFramework>
```

## Step 3: Update your deployment tooling

**aws-lambda-tools-defaults.json:**
```json
{
  "function-runtime": "dotnet10"
}
```

**SAM / CloudFormation:**
```yaml
Runtime: dotnet10
```

**AWS CDK (C#):**
```csharp
Runtime = Runtime.DOTNET_10
```

**Terraform:**
```hcl
runtime = "dotnet10"
```

**Serverless Framework:**
```yaml
runtime: dotnet10
```

## Step 4: Upgrade Amazon.Lambda.* NuGet packages

The `Amazon.Lambda.Core`, `Amazon.Lambda.Serialization.SystemTextJson`, and any event-source packages (`Amazon.Lambda.APIGatewayEvents`, `Amazon.Lambda.SQSEvents`, etc.) publish regularly. Upgrade to current versions that declare `.NET 10` or `net9.0`/`net8.0` compatibility (check the NuGet listing for `TargetFramework` support). Most have kept good compatibility across versions; don't skip this step, as older packages may reference APIs that have moved.

```bash
# Update all Amazon.Lambda.* packages in one pass
dotnet list package --outdated | grep Amazon.Lambda
dotnet add package Amazon.Lambda.Core
dotnet add package Amazon.Lambda.Serialization.SystemTextJson
# add each Amazon.Lambda.* package your project uses
```

## Step 5: If you use Native AOT

If your functions are compiled with Native AOT (`PublishAot=true`), compile the production binary inside the matching container image, not on your developer machine:

```bash
# x86_64 functions
docker run --rm --platform linux/amd64 \
  -v "$PWD":/work -w /work \
  public.ecr.aws/lambda/dotnet:10 \
  dotnet publish -c Release -r linux-x64 --sc true

# arm64 / Graviton functions
docker run --rm --platform linux/arm64 \
  -v "$PWD":/work -w /work \
  public.ecr.aws/lambda/dotnet:10 \
  dotnet publish -c Release -r linux-arm64 --sc true
```

Native AOT binaries link directly to the host OS — an artifact built on macOS or Windows will fail with `invalid ELF header` at cold start.

## Step 6: Build, test, deploy

```bash
# Build the deployment package
dotnet lambda package

# Deploy and verify the runtime
aws lambda update-function-code --function-name <name> --zip-file fileb://function.zip
aws lambda get-function-configuration --function-name <name> --query Runtime
# should return "dotnet10"
```

Run your integration tests against the updated function before promoting to production. .NET 10 is a mature, well-tested upgrade from .NET 8; breaking changes at the application level are rare for typical Lambda workloads.

## Recommended target: dotnet10

The current supported .NET runtime on Lambda is `dotnet10`, running on Amazon Linux 2023 with deprecation scheduled for **November 14, 2028**. That gives you two full years before the next planned migration.

Dates sourced from the [AWS Lambda runtime deprecation table](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html); check it before scheduling — AWS has adjusted dates in the past.

---

The free **[EOLkits scanner](https://eolkits.com/scan)** identifies deprecated Lambda runtimes across your account in your browser — nothing uploaded. Full migration guide, deadline timeline, and per-function analysis: **[eolkits.com/fix/lambda-dotnet8-runtime-deprecated](https://eolkits.com/fix/lambda-dotnet8-runtime-deprecated/)**.
