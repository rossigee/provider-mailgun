# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v0.23.6] - 2026-12-25

### Fixed

- DELETE helpers for bounce, complaint, template, unsubscribe and SMTP credential no longer treat Mailgun HTTP errors as success. Empty success bodies are still ignored.
- SMTP credential update no longer reports success when Mailgun returns a non-2xx status.
- Domain delete calls the v3 `/domains/{name}` path (BaseURL already includes `/v3`) and path-escapes the domain name, so deletes hit the real Mailgun endpoint.
- Webhook GET/PUT/DELETE path-escape domain and event type.

### Changed

- Built with Go 1.27.5 (previously 1.27.4).
- Go module dependencies refreshed. `crossplane-runtime/v2` remains on the rossigee fork `v2.5.0-dev-5` pin. `k8s.io/{api,apimachinery,client-go}` stay on v0.37.3 because controller-runtime v0.25.3 uses structured-merge-diff/v6 and does not compile against Kubernetes 0.38.
