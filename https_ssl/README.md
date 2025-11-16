# HTTPS / SSL Examples and Notes

This folder contains small, focused examples and utilities for working with TLS/SSL termination and related web stack configuration. Use the examples as a starting point — adapt them to your environment and test in staging.

Contents (brief):
- `0-world_wide_web/` : Example or notes related to DNS / public web visibility.
- `1-haproxy_ssl_termination` : HAProxy configuration snippets and notes showing how to perform SSL/TLS termination at the load balancer level.
- `2-redirect_http_to_https` : Example rules and configuration for redirecting HTTP traffic to HTTPS (useful when termination occurs upstream or when enforcing secure access).
- `3-combine_priv_and_fullchain_keys` : Helper scripts and guidance for combining private key and fullchain/cert files if needed by legacy tools or simplified deployments.
- `4-nginx.conf` : Sample `nginx` configuration file. This file may be marked executable for convenience — treat it as a configuration fragment to be included or adapted for your server.

Usage and notes:

- Review the files for the example you want to use and copy them into your deployment repo or server configuration directory.
- When using HAProxy for SSL termination (see `1-haproxy_ssl_termination`):
  - Load the PEM file that combines the certificate and private key (HAProxy expects a single PEM containing cert then key). See `3-combine_priv_and_fullchain_keys` for a helper approach.
  - Configure a frontend to bind on port 443 with `ssl crt /path/to/combined.pem` and a backend that forwards plain HTTP to your web servers.
- For HTTP→HTTPS redirection (see `2-redirect_http_to_https`): implement lean redirect rules either at the proxy/load-balancer level (HAProxy) or inside `nginx`.

Example: combining cert and key (high level):

1. Ensure you have your `privkey.pem` (private key) and `fullchain.pem` (certificate chain + leaf cert).
2. Create a single PEM file for HAProxy or other tools that require combined input:

```sh
cat privkey.pem fullchain.pem > /etc/ssl/private/combined.pem
chmod 600 /etc/ssl/private/combined.pem
```

3. Point HAProxy or the tool at `/etc/ssl/private/combined.pem`.

Helpful utilities:

- This directory previously included a small `dig`-based script for checking DNS records for subdomains. If you want to inspect DNS records quickly, the script can be adapted locally; the repository keeps a copy for reference.

Permissions:

- Example files may include sample permissions (e.g., `4-nginx.conf` marked executable). Adjust permissions to follow your security policy — private keys should be readable only by privileged users.

Support and contributions:

- Feel free to open issues or submit PRs with improvements, additional examples, or corrections. Keep changes minimal and focused on examples or clarifications.
