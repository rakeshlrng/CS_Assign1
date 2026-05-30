CSAsgn1_Debian_OpenSSL_Vulnerability

This small demo shows how using a tiny PRNG seed for RSA key generation makes keys guessable.

Requirements

- Python 3.8+
- pycryptodome

Install dependencies

pip install -r requirements.txt

Run

python CSAsgn1_Debian_OpenSSL_Vulnerability.py

Options

--victim-seed  Seed used by victim (default 42)
--max-guess    Max seed the attacker will try (default 100)
--bits         RSA key size (default 1024)
