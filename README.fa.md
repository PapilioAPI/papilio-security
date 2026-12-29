<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="1120" alt="Papilio Security">
  </picture>
  <h1>Papilio Security</h1>
</div>

[English](README.md) · [راهنما](docs/README.md) · [معماری](ARCHITECTURE.md) · [مشارکت](CONTRIBUTING.md) · [امنیت](SECURITY.md) · [MIT](LICENSE)

هش رمز عبور، امضای درخواست، بررسی توکن و محافظت از داده‌ها با ابزارهای رمزنگاری اختیاری.

کاربرد هر توکن را مشخص کنید. دادهٔ تأیید را نگه دارید و خود توکن را فقط به گیرندهٔ مجاز بدهید.

## نصب از کد محلی

پایتون >=3.11 · دستور را از ریشهٔ مخزن در یک محیط مجازی اجرا کنید.

```sh
python -m pip install .
```

## نمونه

```python
from papilio_security.tokens import Tokens

issuer = Tokens(purpose="invite")
issued = issuer.issue()
presented = issuer.parse(issued.token)
assert presented is not None
assert issuer.matches(presented, issued.verifier)
```

## امکانات اختیاری

`passwords`, `passwords-bcrypt`, `passwords-django`, `passwords-werkzeug`, `passwords-async`, `passwords-dishka`, `stripe`, `slack`, `ed`, `fernet`, `aead`, `xchacha`, `secretstream`, `hpke`, `ige`, `jwe`, `kms-aws`, `kms-vault`, `siv`, `wrap`, `jwt`, `totp`

نمونهٔ نصب

```sh
python -m pip install ".[passwords]"
```

## بسته‌های مرتبط

[`papilio-http`](https://github.com/PapilioAPI/papilio-http) · [`papilio-files`](https://github.com/PapilioAPI/papilio-files) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

[راهنمای استفاده و تنظیمات](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-security/issues)
