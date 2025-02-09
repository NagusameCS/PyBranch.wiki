# Frequently Asked Questions

## General Questions

### Q: Where are my credentials stored?
**A:** Credentials are stored locally in `credentials.enc`, encrypted using Fernet symmetric encryption. The encryption key is stored in `secret.key`.

### Q: How do I reset my password?
**A:** Delete `credentials.enc` and restart PyBranch. You'll be prompted to enter new credentials.

### Q: Can I use multiple email accounts?
**A:** Yes, PyBranch supports multiple accounts. Add them through Settings > Accounts.

## Technical Questions

### Q: Why can't I connect to Gmail?
**A:** Gmail requires an app-specific password. Generate one at:
```
Google Account > Security > 2-Step Verification > App passwords
```

### Q: How do I backup my settings?
**A:** Copy these files to a secure location:
- `secret.key`
- `credentials.enc`
- `config.json`

## Troubleshooting

### Q: Application won't start
1. Check Python version (3.8+)
2. Verify dependencies
3. Check error logs

### Q: Can't send emails
1. Verify internet connection
2. Check SMTP settings
3. Confirm app-specific password