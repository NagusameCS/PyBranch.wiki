# Contributing to PyBranch

## Development Environment Setup

1. **Clone and Setup**
```bash
# Clone repository
git clone https://github.com/yourusername/pybranch.git
cd pybranch

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

2. **Install Development Tools**
```bash
# Testing tools
pip install pytest pytest-cov

# Code quality
pip install black pylint pre-commit

# Setup pre-commit hooks
pre-commit install
```

## Code Style Guidelines

### Python Standards
```python
# Correct
def process_email(recipient: str, subject: str) -> bool:
    """Process email with proper type hints and docstring.
    
    Args:
        recipient: Email recipient address
        subject: Email subject line
        
    Returns:
        bool: Success status of email processing
    """
    return True

# Incorrect
def processEmail(recipient,subject):
    return True
```

### Project Conventions
- Use snake_case for functions and variables
- Use PascalCase for classes
- Maximum line length: 88 characters
- Docstrings: Google style
- Type hints required
- Clear, descriptive variable names

## Git Workflow

1. **Branch Naming**
```bash
feature/description    # New features
bugfix/issue-number   # Bug fixes
docs/description      # Documentation
test/description      # Testing
```

2. **Commit Messages**
```bash
# Format
<type>(<scope>): <description>

# Examples
feat(ui): add drag-and-drop attachment support
fix(smtp): resolve connection timeout issue
docs(wiki): update installation guide
test(email): add unit tests for email validation
```

3. **Pull Request Process**
```bash
# Create feature branch
git checkout -b feature/new-feature

# Make changes and commit
git add .
git commit -m "feat(scope): description"

# Push and create PR
git push origin feature/new-feature
```

## Testing

### Unit Tests
```python
# tests/test_email_validation.py
def test_email_validation():
    client = EmailClient()
    assert client.is_valid_email("test@example.com")
    assert not client.is_valid_email("invalid-email")
```

### Running Tests
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=pybranch tests/

# Run specific test
pytest tests/test_email_validation.py
```

## Documentation

### Code Documentation
```python
def send_email(self, recipients: dict, message: str) -> bool:
    """Send email to specified recipients.
    
    Args:
        recipients: Dictionary containing 'to', 'cc', and 'bcc' lists
        message: Email body content
        
    Returns:
        bool: True if email sent successfully
        
    Raises:
        SMTPException: If email sending fails
    """
```

### Wiki Documentation
- Keep pages focused and concise
- Include code examples
- Add screenshots for UI changes
- Update relevant sections

## Bug Reports

### Template
```markdown
**Description**
[Clear description of the issue]

**Steps to Reproduce**
1. Step 1
2. Step 2
3. Step 3

**Expected Behavior**
[What should happen]

**Actual Behavior**
[What actually happens]

**System Information**
- OS: [e.g., macOS 12.0]
- Python: [e.g., 3.8.5]
- PyBranch Version: [e.g., 1.0.0]
```

## Feature Requests

### Template
```markdown
**Feature Description**
[Clear description of the proposed feature]

**Use Case**
[Why this feature would be useful]

**Implementation Ideas**
[Optional: How might this be implemented]

**Alternatives Considered**
[Optional: Other approaches considered]
```

## Code Review Process

### Checklist
- [ ] Code follows style guidelines
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No new warnings/errors
- [ ] Successfully builds
- [ ] All tests pass

### Review Comments
```
// Good comment
Consider using a context manager here to ensure proper resource cleanup

// Not helpful
This could be better
```

## Release Process

1. **Version Bump**
```python
# Version format: MAJOR.MINOR.PATCH
__version__ = "1.2.3"
```

2. **Update Changelog**
```markdown
## [1.2.3] - 2025-02-09
### Added
- New feature X
### Fixed
- Bug in feature Y
```

3. **Create Release**
```bash
git tag -a v1.2.3 -m "Version 1.2.3"
git push origin v1.2.3
```

## Community Guidelines

- Be respectful and inclusive
- Follow the code of conduct
- Help others learn
- Credit others' work
- Keep discussions on-topic

## Getting Help

- Check existing issues
- Review documentation
- Ask in discussions
- Join community chat