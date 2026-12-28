# Papilio Security architecture

Hash passwords, sign requests, verify tokens and protect data with optional cryptographic backends.

## Usage boundary

Use separate purposes for opaque tokens. Store the verifier and disclose the issued token only to its intended recipient.

## Package boundary

The repository builds `papilio_security` from the directory of the same name at the repository root. Start at [the public API](papilio_security/__init__.py).

The package groups its public code under `crypto`, `pwd`, `signing`, `tokens`.

## Family dependencies

```mermaid
graph LR

    papilio-security -. optional .-> papilio-helpers
```
