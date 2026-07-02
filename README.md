# ThreatLocker DevOps Assessment — Build, Scan & Deploy an ASP.NET App

A minimal ASP.NET Core app used to demonstrate a full **build → scan → deploy** pipeline,
now automated in GitHub Actions.

## Pipeline (`.github/workflows/ci.yml`)
Runs on every push / PR to `main`, cheap checks first (fail fast):

`restore → format --verify-no-changes → build → dependency scan → docker build → trivy image scan`

## Security gates
- **`dotnet format --verify-no-changes`** — fails the build on style/line-ending violations
- **`dotnet list package --vulnerable`** — flags vulnerable NuGet dependencies (app-level CVEs)
- **`trivy image --severity CRITICAL,HIGH --ignore-unfixed`** — scans the built image (OS-level CVEs), gating only on fixable findings

## Key decisions
- Multi-stage Dockerfile (SDK build stage → slim `aspnet` runtime) — smaller image, smaller attack surface
- Published in Release; framework-dependent (runtime is in the base image)
- Triaged image findings: upgraded the one fixable dependency (Newtonsoft.Json 9.0.1 → 13.0.1), scoped the gate to actionable HIGH/CRITICAL
