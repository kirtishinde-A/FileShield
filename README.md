# FileShield – Secure File Encryption & Decryption

A browser-based cybersecurity capstone demonstrating client-side file encryption and decryption.

## Run the application
1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Run `python -m http.server 8000`.
4. Visit http://localhost:8000 in a modern browser.

Use localhost rather than opening the file directly because Web Crypto requires a secure context. No backend or third-party library is required.

## Security design
- AES-256-GCM authenticated encryption protects file confidentiality and detects tampering.
- PBKDF2 with SHA-256 and 250,000 iterations derives an AES key from the user's password.
- A fresh random 16-byte salt and 12-byte IV are generated for each encryption.
- Files and passwords are processed locally in the browser; nothing is sent to a server.
- The `.fsafe` format stores a magic header, original filename, salt, IV and authenticated ciphertext.

## Limitations
This is an educational prototype, not a formally audited product. Passwords cannot be recovered. Very large files may use substantial browser memory. For production use, add security review, streaming/chunked encryption, file-size limits, robust metadata handling and independent cryptographic testing.

## Test
Encrypt a small text or image file with a password of at least 10 characters. Then select the downloaded `.fsafe` file in the decrypt panel and enter the same password. Try a wrong password to confirm authentication failure.
