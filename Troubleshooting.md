# PyBranch Troubleshooting Guide

## Common Issues & Solutions

### Connection Issues

#### SMTP Connection Failures
```
Error: Connection refused
```
**Solutions:**
1. Check internet connection
2. Verify SMTP server settings:
   ```python
   # Default ports
   TLS: 587
   SSL: 465
   ```
3. Ensure firewall allows SMTP traffic
4. Test connection:
   ```bash
   # macOS/Linux
   nc -zv smtp.gmail.com 587
   ```

#### Authentication Errors
```
Error: (535, '5.7.8 Username and Password not accepted')
```
**Solutions:**
1. Verify credentials
2. For Gmail/Yahoo:
   - Enable 2FA
   - Generate app-specific password
   - Use app password instead of account password

### UI Issues

#### Window Not Responding
**Solutions:**
1. Force quit:
   ```bash
   # macOS
   pkill -f "PyBranch"
   ```
2. Clear temporary files:
   ```bash
   rm -rf ~/.pybranch/temp/*
   ```

#### Display Glitches
**Solutions:**
1. Reset window:
   - Press Escape to minimize
   - Reopen window
2. Clear theme cache:
   ```bash
   rm ~/.pybranch/config/theme.json
   ```

### Attachment Issues

#### File Upload Failures
**Solutions:**
1. Check file permissions:
   ```bash
   chmod 644 your_file
   ```
2. Verify file size (< 25MB)
3. Clear temporary attachment cache:
   ```bash
   rm -rf ~/.pybranch/cache/attachments/*
   ```

#### Drag & Drop Not Working
**Solutions:**
1. Check tkinterdnd2 installation:
   ```bash
   pip uninstall tkinterdnd2
   pip install tkinterdnd2
   ```
2. Verify file permissions

### Credential Issues

#### Lost Credentials
**Solutions:**
1. Reset credentials:
   ```bash
   rm secret.key credentials.enc
   ```
2. Restart PyBranch
3. Re-enter credentials

#### Encryption Errors
**Solutions:**
1. Regenerate encryption key:
   ```bash
   rm secret.key
   python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key())" > secret.key
   chmod 600 secret.key
   ```

### Performance Issues

#### Slow Startup
**Solutions:**
1. Clear cache:
   ```bash
   rm -rf ~/.pybranch/cache/*
   ```
2. Remove unused attachments:
   ```bash
   rm -rf ~/.pybranch/temp/*
   ```

#### Memory Usage
**Solutions:**
1. Limit attachment size
2. Clear message editor
3. Restart application

## Diagnostic Tools

### Log Files
```bash
# View logs
cat ~/.pybranch/logs/error.log

# Clear logs
rm ~/.pybranch/logs/*.log
```

### Configuration Reset
```bash
# Full reset
rm -rf ~/.pybranch/*
rm secret.key credentials.enc
```

### Network Testing
```bash
# Test SMTP connection
python -c "import smtplib; server=smtplib.SMTP('smtp.gmail.com', 587); server.starttls()"
```

## Error Messages

### SMTP Errors
| Code | Meaning | Solution |
|------|---------|----------|
| 535  | Auth failed | Check credentials |
| 554  | Transaction failed | Check email format |
| 421  | Service unavailable | Try again later |

### Application Errors
| Error | Solution |
|-------|----------|
| ImportError | Reinstall dependencies |
| PermissionError | Check file permissions |
| KeyError | Reset credentials |

## Prevention

1. Regular Maintenance:
   ```bash
   # Weekly cleanup
   rm -rf ~/.pybranch/temp/*
   rm -rf ~/.pybranch/cache/*
   ```

2. Backup Settings:
   ```bash
   # Backup
   cp secret.key secret.key.bak
   cp credentials.enc credentials.enc.bak
   ```

3. Update Dependencies:
   ```bash
   pip install --upgrade -r requirements.txt
   ```

## Support

If issues persist:
1. Check [GitHub Issues](https://github.com/nagusamecs/pybranch/issues)
2. Create new issue with:
   - Python version
   - Error message
   - Steps to reproduce
   - Log files