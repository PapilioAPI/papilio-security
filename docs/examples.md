# Papilio Security examples

> Development checkout · [Install from source](../README.md#install-from-source) first. Use the matching checkout for any Papilio package named in the examples.

## Try passwords

Use Python 3.11–3.14 and install the extra from PyPI.

```bash
python -m pip install 'papilio-security[passwords]'
```

Save this as `example.py` and run `python example.py`.

```python
from papilio_security.pwd import Passwords

passwords = Passwords()
password = "a local demo password"
stored_hash = passwords.hash(password)
print(passwords.verify_and_update(password, stored_hash))
```

The example prints `(True, None)`. Follow the [passwords guide](https://github.com/amupouya/papilio-security/blob/main/docs/passwords.md)
to enable bcrypt migration or use bounded workers from an async app.
