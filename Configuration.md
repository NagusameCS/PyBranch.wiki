# Configuration Guide

## Global Settings

### Email Providers
```python
SMTP_SERVERS = {
    'Gmail': {
        'host': 'smtp.gmail.com',
        'port': 587,
        'requires_auth': True,
        'tls': True
    },
    # ...other providers
}
```

### Application Settings
1. **Theme Configuration**
   ```python
   COLORS = {
       'background': '#2C2F33',
       'surface': '#3E4347',
       'primary': '#8B9B6B'
   }
   ```

2. **Performance Settings**
   ```python
   SETTINGS = {
       'cache_size': '100MB',
       'auto_save': True,
       'compression': True
   }
   ```

### Custom SMTP Setup
1. Server address
2. Port number
3. Security settings (TLS/SSL)
4. Authentication method

## Advanced Configuration

### Custom Templates
Location: `~/.pybranch/templates/`
Format: JSON