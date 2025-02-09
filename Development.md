# Development Guide

## Setup Development Environment

### 1. Initial Setup
```bash
# Clone repository
git clone https://github.com/nagusamecs/pybranch.git
cd pybranch

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dev dependencies
pip install -r requirements-dev.txt
```

### 2. Code Style
- Follow PEP 8
- Use Black formatter
- Maximum line length: 88
- Docstring format: Google style

### 3. Testing
```bash
# Run tests
pytest tests/

# Coverage report
pytest --cov=pybranch tests/
```

### 4. Git Workflow
1. Fork repository
2. Create feature branch
3. Implement changes
4. Write tests
5. Submit PR

## Architecture
[Detailed architecture diagram and explanation]