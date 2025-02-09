# Installation Guide

## Quick Start

```bash
# Clone repository
git clone https://github.com/yourusername/pybranch.git
cd pybranch

# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On macOS/Linux
# or
.\venv\Scripts\activate  # On Windows

# Install dependencies
pip install -r requirements.txt

# Run PyBranch
python main.py
```

## Detailed Setup Guide

### 1. System Requirements

**Minimum Requirements:**
- Python 3.8 or higher
- 512MB RAM
- 100MB disk space
- Internet connection

**Recommended:**
- Python 3.10+
- 1GB RAM
- 250MB disk space
- Stable internet connection

### 2. Python Installation

**macOS:**
```bash
# Using Homebrew
brew install python@3.10

# Verify installation
python3 --version
```

**Dependencies Check:**
```bash
python3 -c "import tkinter; print(tkinter.TkVersion)"
# Should output 8.6 or higher
```

### 3. Installation Steps

1. **Clone Repository:**
```bash
git clone https://github.com/yourusername/pybranch.git
cd pybranch
```

2. **Virtual Environment Setup:**
```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate  # macOS/Linux
```

3. **Install Dependencies:**
```bash
# Upgrade pip
pip install --upgrade pip

# Install requirements
pip install -r requirements.txt
```

4. **Verify Installation:**
```bash
python -c "import tkinter, cryptography, PIL, tkinterdnd2"
```

### 4. Common Issues & Solutions

#### TkinterDnD2 Installation Issues

```bash
# If tkinterdnd2 fails to install:
pip uninstall tkinterdnd2
pip install --no-cache-dir tkinterdnd2

# Alternative installation
git clone https://github.com/pmgagne/tkinterdnd2.git
cd tkinterdnd2
pip install .
```

#### Cryptography Module Issues

```bash
# If cryptography fails:
xcode-select --install  # On macOS
pip install --upgrade cryptography
```

#### Pillow Dependencies

```bash
# macOS
brew install libtiff libjpeg webp little-cms2

# Reinstall Pillow
pip uninstall Pillow
pip install --no-cache-dir Pillow
```

### 5. Post-Installation Setup

1. **First Run Configuration:**
```bash
python main.py
```

2. **Verify File Permissions:**
```bash
# Set correct permissions for credential files
chmod 600 secret.key credentials.enc
```

3. **Test Email Configuration:**
- Configure SMTP settings
- Test connection
- Send test email

### 6. Development Setup

1. **Install Development Dependencies:**
```bash
pip install pytest black pylint
```

2. **Configure Git:**
```bash
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

3. **Setup Pre-commit Hooks:**
```bash
# Install pre-commit
pip install pre-commit
pre-commit install
```

### 7. Troubleshooting

#### Connection Issues
```bash
# Test SMTP connection
python -c "import smtplib; server=smtplib.SMTP('smtp.gmail.com', 587); server.starttls()"
```

#### UI Issues
```bash
# Reset configuration
rm -f ~/.pybranch/config.json
```

#### Encryption Issues
```bash
# Regenerate encryption key
rm secret.key
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key())" > secret.key
chmod 600 secret.key
```

### 8. Verification

Run the test suite:
```bash
pytest tests/
```

### 9. Update Instructions

```bash
# Pull latest changes
git pull origin main

# Update dependencies
pip install -r requirements.txt --upgrade

# Run database migrations (if any)
python manage.py migrate
```

### 10. Support

If you encounter issues:
1. Check the FAQ in README
2. Search existing GitHub issues
3. Open a new issue with:
   - Python version (`python --version`)
   - OS details
   - Error messages
   - Steps to reproduce

### 11. Security Notes

- Keep `secret.key` secure
- Use app-specific passwords
- Don't share credential files
- Keep Python updated

## Next Steps

- Read the [[Usage Guide]]
- Configure your email providers
- Set up email templates
- Join the community discussions