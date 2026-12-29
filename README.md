<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Security">
  </picture>
  <h1>Papilio Security</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/papilio-security/blob/main/CHANGELOG.md"><img alt="Repository version 0.0.1" src="https://img.shields.io/badge/version-0.0.1-2458B8"></a>
    <a href="https://pypi.org/project/papilio-security/"><img alt="PyPI" src="https://img.shields.io/pypi/v/papilio-security?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/papilio-security/"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/papilio-security/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/papilio-security/tree/main/docs">Documentation</a> ·
    <a href="https://github.com/PapilioAPI/papilio-security/releases">Releases</a> ·
    <a href="https://github.com/PapilioAPI/papilio-security/blob/main/CHANGELOG.md">Changelog</a> ·
    <a href="https://github.com/PapilioAPI/papilio-security/blob/main/CONTRIBUTING.md">Contributing</a> ·
    <a href="https://github.com/PapilioAPI/papilio-security/issues">Issues</a> ·
    <a href="https://github.com/PapilioAPI/papilio-security/blob/main/README.fa.md">فارسی</a>
  </p>
</div>

Hash passwords, sign requests, verify tokens and protect data with optional cryptographic backends.

Use separate purposes for opaque tokens. Store the verifier and disclose the issued token only to its intended recipient.

## Installation

```sh
python -m pip install papilio-security
```

## Quickstart

Issue an invitation token. Send the token to its recipient and store only its verifier for the later check.

```python
from papilio_security.tokens import Tokens

issuer = Tokens(purpose="invite")
issued = issuer.issue()
presented = issuer.parse(issued.token)
assert presented is not None
assert issuer.matches(presented, issued.verifier)
```

## Optional features

`passwords`, `passwords-bcrypt`, `passwords-django`, `passwords-werkzeug`, `passwords-async`, `passwords-dishka`, `stripe`, `slack`, `ed`, `fernet`, `aead`, `xchacha`, `secretstream`, `hpke`, `ige`, `jwe`, `kms-aws`, `kms-vault`, `siv`, `wrap`, `jwt`, `totp`

```sh
python -m pip install "papilio-security[passwords]"
```

## Guides

- [GitHub](https://github.com/PapilioAPI/papilio-security/blob/main/docs/signing.md)
- [Stripe](https://github.com/PapilioAPI/papilio-security/blob/main/docs/stripe.md)
- [HMAC and Ed25519 for application-defined messages](https://github.com/PapilioAPI/papilio-security/blob/main/docs/verify.md)

## Related packages

[`papilio-http`](https://github.com/PapilioAPI/papilio-http) · [`papilio-files`](https://github.com/PapilioAPI/papilio-files) · [All Papilio packages](https://github.com/PapilioAPI/papilio#explore-the-ecosystem)

## License

This project is distributed under the [MIT License](https://github.com/PapilioAPI/papilio-security/blob/main/LICENSE).

---

[Architecture](https://github.com/PapilioAPI/papilio-security/blob/main/ARCHITECTURE.md) · [Contributing](https://github.com/PapilioAPI/papilio-security/blob/main/CONTRIBUTING.md) · [Security](https://github.com/PapilioAPI/papilio-security/blob/main/SECURITY.md)
