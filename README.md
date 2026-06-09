# 1Password Connect Helm Chart

Wrapper around the [official 1Password Connect Helm chart](https://github.com/1Password/connect-helm-charts) for deploying Connect server and the Kubernetes operator.

## What this baseline does

- Deploys 1Password Connect API and operator from the upstream chart.
- Ships **placeholder credentials only** (`changeme`) — override in your private values repo.
- Ingress defaults to `*.example.com` hosts; disable or override for your environment.

## Required overrides

| Value | Where | Notes |
|-------|-------|-------|
| Connect credentials | `onepassword.connect.credentials_base64` | Base64-encoded Connect credentials JSON from 1Password |
| Operator token | `onepassword.operator.token.value` | Connect operator service account token |
| Ingress hosts | `onepassword.connect.ingress.hosts` | Your Connect API hostname(s) |

## Install

```bash
helm repo add expectedbehaviors https://expectedbehaviors.github.io/onepassword-connect
helm install onepassword-connect expectedbehaviors/onepassword-connect \
  -f my-values.yaml -n onepassword --create-namespace
```

## Render & validation

```bash
helm dependency update . && helm template onepassword-connect . -f values.yaml -n onepassword
```

Placeholder `changeme` values render for CI; supply real credentials only in your private values at deploy time.

## Argo CD

Point your Application at this repo (path: `.`) and pass credentials and ingress overrides from your private values repo. Never store real tokens or credentials in this public chart.

## Support this project

I build tools to get the best homelab experience I can from what's available and to grow as a programmer along the way. If you'd like to contribute, donations go toward homelab operating costs and subscriptions that keep this tooling maintained. Optional and appreciated.

[![Donate with PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/donate/?business=9RHVW92WMWQNL&no_recurring=0&item_name=Optional+donations+help+support+Expected+Behaviors%E2%80%99+open+source+work.+Thank+you.&currency_code=USD)
