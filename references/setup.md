# Setup And Troubleshooting

Use this reference when the user wants to rate a session but `vtcli` is not ready yet.

## Install the CLI

```bash
npm install -g vibetracker-cli
```

## Install the skill

If `vtcli` is already installed:

```bash
vtcli skill install
```

Direct `skills` installer fallback:

```bash
npx skills add https://github.com/Skeegan123/vibetracker-rate --skill vibetracker-rate
```

If the user is developing locally from source instead of the published package:

```bash
cd vibetracker-cli
npm install
npm run build
npm link
```

## Authenticate

Interactive login:

```bash
vtcli auth login
```

Non-interactive login with an API key:

```bash
vtcli auth login --api-key <api-key>
```

Check status:

```bash
vtcli auth status
```

## Basic submission examples

Minimal:

```bash
vtcli opinion add --model gpt-5.4 --score 1
```

With a comment:

```bash
vtcli opinion add --model gpt-5.4 --score -1 --comment "Lost track of the requested changes."
```

With optional context:

```bash
vtcli opinion add \
  --model gpt-5.4 \
  --score 0 \
  --use-case coding \
  --interface api \
  --tool-id openai-api
```

## Troubleshooting

If auth is missing:

- run `vtcli auth login`
- or set `VTCLI_API_KEY`

If the model looks close but the CLI rejects it:

- ask the user for the exact model slug instead of guessing repeatedly
- prefer a slug already shown by the harness or returned by prior CLI/API output

If optional context is uncertain:

- omit it
- submit the rating with only the required fields and the exact comment

If the user wants custom freeform values for interface, use case, or tool:

- treat that as potentially unsupported until the CLI confirms it
- do not silently coerce the value into a made-up enum
