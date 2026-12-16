# Password Strength Checker (Python)

Scores a password out of five on length, uppercase, lowercase, digits and special characters, using regular expressions, and prints what is missing.

```bash
python password_strength_checker.py
```

A rules-based checker, which is what most sites actually use, and it shares their weakness: `Passw0rd!` scores full marks while `correct horse battery staple` does not. Entropy or a breached-password list would be the better measure.
