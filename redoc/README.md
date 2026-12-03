# Overview

## Redoc tool

Redoc is an open-source tool for generating documentation from OpenAPI (fka Swagger) definitions. Redoc is the
community version of Redocly API documentation tool.

* https://github.com/Redocly/redoc
* https://redocly.com/redoc
* https://redocly.com/docs/redoc/deployment/intro

## Redocly CLI

Redocly CLI (fka OpenAPI CLI) toolbox with rich validation and bundling features.

* https://github.com/Redocly/redocly-cli
* https://redocly.com/docs/cli/commands/build-docs/
* https://redocly.com/docs/cli/
* https://redocly.com/redocly-cli

## Build documentation

- Install Redocly CLI (https://redocly.com/docs/redoc/deployment/cli/)
  ```
  podman pull docker.io/redocly/cli
  ```
- Clone this repo and go to redoc folder
  ```
  git clone git@github.com:iana-org/rzm-api.git
  cd redoc
  ```
- Get the latest copy of tld-manager.json and put it in redoc folder
  ```
  https://github.com/iana-internal/rzms/blob/master/external-tld-manager/external-tld-manager-api/src/main/resources/openapi/openapi.yaml
  ```
- Validate specification file and update if needed.
  ```
  cd docs/spec
  podman run --rm -v "$PWD":/spec docker.io/redocly/cli lint tld-manager.yaml
  ```
- Generate tld-manager.json from tld-manager.yaml
  ```
  cd docs/spec
  
  podman run --rm -v "$PWD":/spec docker.io/redocly/cli bundle tld-manager.yaml \
  --ext json \
  --output=tld-manager.json
  
  chmod 644 tld-manager.json  # the container writes it as 600
  ```
- Update template.hbs if needed.
- Generate HTML-file
  ```
  cd redoc 
  
  podman run --rm \
  -v "$PWD":/spec \
  -v "$PWD/../docs/spec":/openapi:ro \
  -v "$PWD/../docs":/docs \
  docker.io/redocly/cli build-docs \
  /openapi/tld-manager.yaml \
  --template=template.hbs \
  --output=/docs/redoc.html
  ```
- Review redoc.html