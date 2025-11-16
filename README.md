# ALU Webstack

Lightweight repository of configuration snippets and examples for setting up HTTPS and SSL termination for simple web stacks. This repo collects working examples for HAProxy SSL termination, HTTP-to-HTTPS redirects, combining certificate files, and a reference `nginx` configuration.

Purpose: provide small, reproducible configuration pieces that can be adapted for learning, testing, or simple deployments.

Key folders:
- `https_ssl/`: a curated set of examples and utilities for ACME/SSL and proxying (see `https_ssl/README.md` for detailed steps).

Quick start:
1. Inspect `https_ssl/README.md` for an overview of the SSL examples and step-by-step instructions.
2. Copy or adapt the example files into your environment; these are snippets and may require changes for production.

Notes:
- These files are examples — validate and test in a staging environment before using in production.
- File `https_ssl/4-nginx.conf` may be executable in this repo for convenience; treat it as a sample configuration fragment for `nginx`.

