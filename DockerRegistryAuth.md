# Authentication with Docker Registry

- [Token Authentication Specification](https://docs.docker.com/registry/spec/auth/token/)

## Authentication scheme
![](https://docs.docker.com/registry/images/v2-registry-auth.png)

## Authentication service

- [https://auth.docker.io/token](https://auth.docker.io/token) : May request a new JSON access token
- Request new token with curl : `curl -X GET https://auth.docker.io/token | jq`