# Security Guide

## Encryption System

### 1. Credential Storage
- Fernet symmetric encryption
- Local-only storage
- Secure memory handling

### 2. File Permissions
```bash
# Set correct permissions
chmod 600 secret.key
chmod 600 credentials.enc
```

### 3. App-Specific Passwords
- Required for:
  - Gmail
  - Yahoo
  - iCloud

### 4. Security Best Practices
1. Never share `secret.key`
2. Use unique passwords
3. Enable 2FA
4. Regular security audits

## Security Features
[*] TLS/SSL encryption
[*] Local storage only
[*] Memory sanitization
[*] Secure key storage