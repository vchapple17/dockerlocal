# SSL Certificates Setup

This directory contains SSL certificates for local development.

## Generate Certificates with mkcert

1. Install mkcert:

   ```bash
   # macOS
   brew install mkcert

   # Linux
   sudo apt install libnss3-tools
   wget -O mkcert https://github.com/FiloSottile/mkcert/releases/download/v1.4.4/mkcert-v1.4.4-linux-amd64
   chmod +x mkcert
   sudo mv mkcert /usr/local/bin/
   ```

2. Install local CA:

   ```bash
   mkcert -install
   ```

3. Generate certificates for your domains:

   ```bash
   cd nginx/certs

   # For Nuxt app
   mkcert sns-web.dev "*.sns-web.dev"

   # For React Native app
   mkcert sns-rn.dev "*.sns-rn.dev"
   ```

4. The certificates will be generated as:
   - `sns-web.dev.pem` and `sns-web.dev-key.pem`
   - `sns-rn.dev.pem` and `sns-rn.dev-key.pem`

## Add to /etc/hosts

Add these entries to your `/etc/hosts` file:

```
127.0.0.1 portfolio.dev
127.0.0.1 sns-web.dev
127.0.0.1 www.sns-web.dev
127.0.0.1 sns-rn.dev
127.0.0.1 www.sns-rn.dev
```

## Note

The certificates are gitignored and should not be committed to version control.
