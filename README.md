<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="1120" alt="Papilio Security">
  </picture>
  <h1>Papilio Security</h1>
</div>

[فارسی](README.fa.md) · [Guides](docs/README.md) · [Architecture](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)

Hash passwords, sign requests, verify tokens and protect data with optional cryptographic backends.

Use separate purposes for opaque tokens. Store the verifier and disclose the issued token only to its intended recipient.

## Install from a checkout

Python >=3.11 · Run from the repository root in a virtual environment.

```sh
python -m pip install .
```

## Example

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

Example installation

```sh
python -m pip install ".[passwords]"
```

## Related packages

[`papilio-http`](https://github.com/PapilioAPI/papilio-http) · [`papilio-files`](https://github.com/PapilioAPI/papilio-files) · [All Papilio packages](https://github.com/PapilioAPI/papilio#explore-the-ecosystem)

[Usage and configuration](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-security/issues)
