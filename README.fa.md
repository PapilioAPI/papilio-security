<div align="center" dir="rtl">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Security">
  </picture>
  <h1>Papilio Security</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/papilio-security/blob/main/CHANGELOG.md"><img alt="Repository version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-2458B8"></a>
    <a href="https://pypi.org/project/papilio-security/"><img alt="PyPI" src="https://img.shields.io/pypi/v/papilio-security?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/papilio-security/"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/papilio-security/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/papilio-security/tree/main/docs">مستندات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-security/releases">انتشارها</a> ·
    <a href="https://github.com/PapilioAPI/papilio-security/blob/main/CHANGELOG.md">تغییرات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-security/blob/main/CONTRIBUTING.md">مشارکت</a> ·
    <a href="https://github.com/PapilioAPI/papilio-security/issues">گزارش مشکل</a> ·
    <a href="https://github.com/PapilioAPI/papilio-security/blob/main/README.md">English</a>
  </p>
</div>

<div dir="rtl">

هش رمز عبور، امضای درخواست، بررسی توکن و محافظت از داده‌ها با ابزارهای رمزنگاری اختیاری.

کاربرد هر توکن را مشخص کنید. دادهٔ تأیید را نگه دارید و خود توکن را فقط به گیرندهٔ مجاز بدهید.

## نصب

<div dir="ltr">

```sh
python -m pip install papilio-security
```

</div>

## نمونهٔ استفاده

توکن دعوت را به گیرنده بدهید و برای بررسی بعدی فقط مقدار verifier را نگه دارید.

<div dir="ltr">

```python
from papilio_security.tokens import Tokens

issuer = Tokens(purpose="invite")
issued = issuer.issue()
presented = issuer.parse(issued.token)
assert presented is not None
assert issuer.matches(presented, issued.verifier)
```

</div>

## امکانات اختیاری

`passwords`, `passwords-bcrypt`, `passwords-django`, `passwords-werkzeug`, `passwords-async`, `passwords-dishka`, `stripe`, `slack`, `ed`, `fernet`, `aead`, `xchacha`, `secretstream`, `hpke`, `ige`, `jwe`, `kms-aws`, `kms-vault`, `siv`, `wrap`, `jwt`, `totp`

<div dir="ltr">

```sh
python -m pip install "papilio-security[passwords]"
```

</div>

## راهنماهای کاربردی

- [GitHub](https://github.com/PapilioAPI/papilio-security/blob/main/docs/signing.md)
- [Stripe](https://github.com/PapilioAPI/papilio-security/blob/main/docs/stripe.md)
- [HMAC and Ed25519 for application-defined messages](https://github.com/PapilioAPI/papilio-security/blob/main/docs/verify.md)

## بسته‌های مرتبط

[`papilio-http`](https://github.com/PapilioAPI/papilio-http) · [`papilio-files`](https://github.com/PapilioAPI/papilio-files) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

## مجوز

کد این پروژه با [مجوز MIT](https://github.com/PapilioAPI/papilio-security/blob/main/LICENSE) منتشر می‌شود.

---

[معماری](https://github.com/PapilioAPI/papilio-security/blob/main/ARCHITECTURE.md) · [مشارکت](https://github.com/PapilioAPI/papilio-security/blob/main/CONTRIBUTING.md) · [امنیت](https://github.com/PapilioAPI/papilio-security/blob/main/SECURITY.md)

</div>
