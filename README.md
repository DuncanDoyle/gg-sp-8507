# Gloo Gateway Reproducer Template

## Installation

Add Gloo Gateway Helm repo:
```
helm repo add glooe https://storage.googleapis.com/gloo-ee-helm
```

Export your Gloo Gateway License Key to an environment variable:
```
export GLOO_GATEWAY_LICENSE_KEY={your license key}
```

Install Gloo Gateway:
```
cd install
./install-gloo-gateway-with-helm.sh
```

> NOTE
> The Gloo Gateway version that will be installed is set in a variable at the top of the `install/install-gloo-gateway-with-helm.sh` installation script.

## Setup the environment

Run the `install/setup.sh` script to setup the environment:

- Create the required namespaces
- Deploy the Gateway
- Deploy the HTTPBin application
- Deploy the Reference Grants
- Deploy the HTTPRoute (K8S Gateway API)

```
./setup.sh
```

## Access the HTTPBin application

__K8S Gateway API:__

Working endpoint:
```
curl -v http://api.example.com/headers
```

Non-working endpoints:
```
curl -v http://api.example.com/anything

curl -v http://api.example.com/get
```