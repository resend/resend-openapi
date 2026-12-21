# Resend's OpenAPI Spec

This repository contains the [OpenAPI specification](https://www.openapis.org/) for Resend's API.

## Integrate with or test the Resend API without sending an email

Try the Resend API in a virtual sandbox before you set up an API key. The button below opens Beeceptor with [resend.yaml](./resend.yaml) already selected. Create a sandbox, then use its base URL in your client to see how it handles a simulated email ID.

<a href="https://beeceptor.com/openapi-mock-server/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fresend%2Fresend-openapi%2Fmain%2Fresend.yaml"><img src="https://cdn.beeceptor.com/assets/images/buttons/mock-openapi-with-beeceptor.png" alt="Launch virtual sandbox on Beeceptor" width="376" /></a>

To try it with curl, set `SANDBOX_URL` to your sandbox’s base URL and run the example below. Use only sample data and leave out your Resend API key.

```sh
curl "$SANDBOX_URL/emails" -H 'Content-Type: application/json' \
  -d '{"from":"demo@example.com","to":["reader@example.com"],"subject":"Sandbox test","text":"Hello"}'
```

The sandbox returns a simulated response without delivering email.

## Contributing

The source of truth is `resend.yaml`. Do not edit `resend.json` directly — it is auto-generated from the YAML file on every push to `main`.
