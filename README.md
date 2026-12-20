# BrowserBox Helm charts

**Deploying the Helm chart and need a key?** [**Get your product key**](https://browserbox.io/go/gh-helm-charts-readme-key?to=truenas). The pod will not start without a valid license key. A commercial license is $149/seat/year. Evaluation options on `browserbox.io/evaluate`:

- Free 14-day validated-organization evaluation via work email (reviewed, up to 2 concurrent sessions, no payment details).
- $5 14-day company-domain instant evaluation (2 concurrent sessions) with a $5 promo code toward a commercial license.
- $29/seat 7-day paid evaluation with any email, refunded after a commercial license payment clears (otherwise all sales are final).

Helm repository for the BrowserBox chart: remote browser isolation (RBI) you host yourself. Chromium sessions run inside your own cluster and stream only pixels, audio, document previews and DevTools views to the user's device.

The chart installs the official container image pinned by digest (`ghcr.io/browserbox/browserbox:21.1.10`). Set `acceptAgreement=true` after reading the terms linked from the chart README.

## Install

```bash
helm repo add browserbox https://browserbox.github.io/helm-charts
helm repo update
kubectl create namespace browserbox
kubectl -n browserbox create secret generic browserbox-license \
  --from-literal=license-key='YOUR-LICENCE-KEY'
helm install browserbox browserbox/browserbox -n browserbox \
  --set acceptAgreement=true \
  --set license.existingSecret=browserbox-license \
  --set hosts.main=browser.example.com \
  --set hosts.audio=audio.browser.example.com \
  --set hosts.docs=docs.browser.example.com \
  --set hosts.devtools=devtools.browser.example.com \
  --set ingress.enabled=true
```

You need four distinct hostnames pointing at your ingress controller, Kubernetes 1.24 or later, and about 4 GB of memory per pod (1 GiB of it is an in-memory `/dev/shm`). Values and options are in the chart's own README inside the package (`helm show readme browserbox/browserbox`).

## Tested

`helm lint --strict` is clean, and the chart rendered and started on k3s 1.37 until it reached the licence check (a placeholder key was rejected by the licensing server, as expected). A full streaming session through TLS ingress has not been tested yet.

Source: https://github.com/BrowserBox/BrowserBox
