# Welcome to PyBranch Wiki

```ascii
 ____        ____                      _     
|  _ \ _    | __ ) _ __ __ _ _ __   ___| |__  
| |_) | | | |  _ \| '__/ _` | '_ \ / __| '_ \ 
|  __/| |_| | |_) | | | (_| | | | | (__| | | |
|_|    \__, |____/|_|  \__,_|_| |_|\___|_| |_|
       |___/                                   
```

## What is PyBranch?

PyBranch is a modern, secure SMTP email client built with Python and Tkinter. It features a dark olive theme and prioritizes local-first security, offering an alternative to cloud-based email clients.

## Key Features

[+] **Security First**
- Local encrypted credential storage
- Zero cloud dependency
- TLS/SSL support
- App-specific password support

[+] **Modern Interface**
- Dark olive themed UI
- Drag & drop attachments
- Rich text composition
- Intuitive layout

[+] **Email Management**
- IMAP inbox support
- Built-in templates
- Multi-account support
- Custom SMTP servers

## Project Structure

```
PyBranch/
├── main.py               # Application entry
├── credentials_manager.py # Security handling
├── smtp_presets.py       # Server configs
├── styles.py            # UI theming
└── splash_screen.py     # Loading UI
```

## Quick Navigation

| Section | Description |
|---------|-------------|
| [[Installation]] | Setup guide |
| [[Usage]] | Basic usage |
| [[Configuration]] | Settings & customization |
| [[Security]] | Security features |
| [[Development]] | Contributing guide |
| [[FAQ]] | Common questions |

## Getting Started

1. **Prerequisites**
   - Python 3.8+
   - 512MB RAM
   - 100MB disk space

2. **Basic Setup**
   ```bash
   git clone https://github.com/yourusername/pybranch.git
   cd pybranch
   pip install -r requirements.txt
   python main.py
   ```

## Architecture Overview

PyBranch follows a modular architecture:

- **UI Layer**: Tkinter-based interface with custom theming
- **Security Layer**: Credential encryption and management
- **Network Layer**: SMTP/IMAP communication
- **State Management**: Local configuration handling

## Need Help?

- Check the [[FAQ]] for common questions
- Browse [[Troubleshooting]] for issues
- Visit [[Contributing]] to help improve PyBranch

## License

PyBranch is licensed under GNU GPL v3.0. See [[License]] for details.