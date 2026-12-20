# Resend's OpenAPI Spec

This repository contains the [OpenAPI specification](https://www.openapis.org/) for Resend's API.

## Try the API without sending email

Create a Beeceptor sandbox from [resend.yaml](./resend.yaml) to test how your client handles a simulated email ID. Use sample data only and leave out your Resend API key.

<a href="https://beeceptor.com/openapi-mock-server/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fresend%2Fresend-openapi%2Fmain%2Fresend.yaml"><img src="https://cdn.beeceptor.com/assets/images/buttons/mock-openapi-with-beeceptor.png" alt="Launch virtual sandbox on Beeceptor" width="376" /></a>

Set `SANDBOX_URL` to the generated base URL, then run:

```sh
curl "$SANDBOX_URL/emails" -H 'Content-Type: application/json' \
  -d '{"from":"demo@example.com","to":["reader@example.com"],"subject":"Sandbox test","text":"Hello"}'
```

The sandbox returns a simulated response without delivering email.

## Contributing

The source of truth is `resend.yaml`. Do not edit `resend.json` directly — it is auto-generated from the YAML file on every push to `main`.
