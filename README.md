# Traefik Reverse Proxy Example

This is a bare-metal example of configuring Traefik reverse proxy with Docker provider for services.

## Reference

https://doc.traefik.io/traefik/setup/docker/

## Generate Self-signed Certificate

Before Traefik can serve HTTPS locally it needs a certificate. In production you’d use one from a trusted CA, but for a single‑machine stack a quick self‑signed cert is enough. We can create one with openssl by running the following commands:

```
$ mkdir ~/.cert
$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout ~/.certs/local.key -out ~/.certs/local.crt \
  -subj "/CN=*.docker.localhost"
```

## Traefik Dashboard Credentials

In production, it is advisable to have some form of authentication/security for the Traefik dashboard. Traefik can be secured with the [basic‑auth middleware](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/basicauth/). To do this, generate a hashed username / password pair that Traefik’s middleware will validate:

```
$ htpasswd -nb admin "P@ssw0rd" | sed -e 's/\$/\$\$/g'
```

Generated password hash from above would be used as dashboard basic auth configurations.

> In the YAML configurations of proxy service we provided all paths relative to the container path according to the volume mounts created for the service.