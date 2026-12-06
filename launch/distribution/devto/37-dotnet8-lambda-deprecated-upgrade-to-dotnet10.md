---
title: "dotnet8 Lambda deprecated November 10, 2026 — upgrade path to dotnet10"
canonical_url: https://eolkits.com/migrate/lambda-dotnet-8-eol/
description: AWS Lambda deprecated dotnet8 on Nov 10, 2026. Security patches stopped; function-create blocks follow Jul 29, 2027. Here are the exact IaC changes, NuGet updates, and the one thing that makes this migration easier than upgrading Python runtimes.
tags: dotnet, aws, lambda, serverless
---

If your AWS Health Dashboard shows this notification:

```
[AWS Lambda] End of support for .NET 8 (dotnet8) runtime in AWS Lambda
```

the deprecation already happened. Per the [AWS Lambda runtime deprecation table](https://docs.aws.amazon.com/lambda/latest/dg/runtime-support-policy.html), `dotnet8` passed its deprecation date on **November 10, 2026** — the same day Microsoft ended .NET 8 support.

Here are the exact dates and what each one means for your deployments.

## The timeline

| Phase | dotnet8 date |
|---|---|
| Deprecation (security patches stop) | **Nov 10, 2026** |
| Block function create | **Jul 29, 2027** |
| Block function update | **Aug 31, 2027** |

Right now (December 2026), your `dotnet8` functions still invoke normally and you can still create and update them through the CLI, SAM, and CloudFormation. The Lambda console blocked creates at deprecation, but the APIs have not. The Jul 29 date is when the API itself starts blocking new function creation. That gives you roughly eight months to upgrade before anything breaks.

## The upgrade target: dotnet10

`dotnet10` launched on Lambda in January 2026 and runs on Amazon Linux 2023. Its own deprecation isn't scheduled until **November 14, 2028** — a full two years of runway.

There are four things to change in a typical .zip-deployed Lambda function.

### 1. Update the target framework

In every Lambda function's `.csproj`:

```xml
<!-- Before -->
<TargetFramework>net8.0</TargetFramework>

<!-- After -->
<TargetFramework>net10.0</TargetFramework>
```

### 2. Update the runtime in your IaC

Pick your deployment tool:

```yaml
# SAM / CloudFormation
Runtime: dotnet10
```

```typescript
// AWS CDK (TypeScript)
runtime: lambda.Runtime.DOTNET_10,
```

```python
# AWS CDK (Python)
runtime=_lambda.Runtime.DOTNET_10,
```

```hcl
# Terraform
runtime = "dotnet10"
```

```json
// aws-lambda-tools-defaults.json (dotnet CLI deploy)
{
  "function-runtime": "dotnet10"
}
```

### 3. Update your Amazon.Lambda NuGet packages

The Lambda SDK packages ship net10.0 targets as of their current releases. Update to the latest versions before rebuilding:

```xml
<PackageReference Include="Amazon.Lambda.Core" Version="3.4.0" />
<PackageReference Include="Amazon.Lambda.Serialization.SystemTextJson" Version="2.4.4" />
<!-- If using ASP.NET Core integration -->
<PackageReference Include="Amazon.Lambda.AspNetCoreServer" Version="9.*" />
```

Check [nuget.org/packages/Amazon.Lambda.Core](https://www.nuget.org/packages/Amazon.Lambda.Core) for the latest stable version at the time you upgrade — `3.4.0` is current as of December 2026 and explicitly lists `net10.0` as a supported target framework.

### 4. Native AOT functions: rebuild in the target container

If you compile with Native AOT, the binary must be built on the same OS it will run on. Both `dotnet8` and `dotnet10` run on Amazon Linux 2023, so the base image changes but the OS does not:

```bash
# x86_64
docker run --rm \
  --platform linux/amd64 \
  -v $(pwd):/src \
  -w /src \
  public.ecr.aws/lambda/dotnet:10 \
  dotnet publish -c Release -r linux-x64 --self-contained true

# arm64 (Graviton)
docker run --rm \
  --platform linux/arm64 \
  -v $(pwd):/src \
  -w /src \
  public.ecr.aws/lambda/dotnet:10 \
  dotnet publish -c Release -r linux-arm64 --self-contained true
```

## The key difference from Python and Node.js upgrades

When you move a Python function from `python3.10` to `python3.12`, the base OS shifts from Amazon Linux 2 (glibc 2.26) to Amazon Linux 2023 (glibc 2.34). Native wheels must be rebuilt. There are also hard stdlib removals (`distutils`, `imp`, `asyncore`).

`dotnet8` and `dotnet10` both run on **Amazon Linux 2023**. There is no glibc version change. No package rebuilds for glibc compatibility. No stdlib modules removed in the .NET 10 BCL that commonly affect Lambda functions. For most functions, the upgrade is the four steps above, a rebuild, and a redeploy.

The only scenario that adds complexity is Native AOT: the binary must be recompiled for net10.0, which is what step 4 covers.

## Find all your dotnet8 functions

```bash
# List all dotnet8 functions in one region
aws lambda list-functions \
  --query "Functions[?Runtime=='dotnet8'].[FunctionName,Architectures]" \
  --output table

# Repeat for each region your account uses
aws lambda list-functions \
  --region eu-west-1 \
  --query "Functions[?Runtime=='dotnet8'].[FunctionName,Architectures]" \
  --output table
```

Match the function names back to your SAM templates, CDK stacks, or Terraform modules to find every file that needs a runtime string change.

## Before you redeploy

1. Update `TargetFramework` to `net10.0` in every affected `.csproj`.
2. Update the runtime identifier in every IaC file.
3. Update Amazon.Lambda.* NuGet packages to current releases.
4. Run `dotnet build` and fix any breaking changes surfaced by the compiler.
5. If using Native AOT, rebuild inside the `public.ecr.aws/lambda/dotnet:10` container for the correct architecture.
6. Deploy to a non-production alias first and run a smoke test before updating the production alias.

The Jul 29, 2027 block date gives you time to plan, but the unpatched window started November 10. Functions that handle sensitive data or face the internet are running without runtime security patches today — prioritize those first.

---

The free **[EOLkits scanner](https://eolkits.com/scan)** finds every deprecated Lambda runtime across your account in about 30 seconds — nothing uploaded. Full migration checklist and IaC examples: **[eolkits.com/migrate/lambda-dotnet-8-eol](https://eolkits.com/migrate/lambda-dotnet-8-eol/)**.
