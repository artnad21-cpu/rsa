# CLAUDE.md - RSA Project Guide for AI Assistants

## Project Overview

**Repository**: rsa
**Purpose**: RSA cryptography implementation and utilities
**Status**: Fresh repository - initial setup phase

This document provides comprehensive guidance for AI assistants (like Claude) working on this codebase.

---

## Repository Structure

### Current State
This is a fresh repository. The recommended structure for an RSA cryptography project:

```
rsa/
├── src/                    # Source code
│   ├── core/              # Core RSA implementation
│   ├── utils/             # Utility functions
│   ├── tests/             # Test files
│   └── examples/          # Example usage
├── docs/                  # Documentation
├── tests/                 # Integration tests
├── benchmarks/            # Performance benchmarks
├── CLAUDE.md             # This file
├── README.md             # Project README
├── LICENSE               # License file
└── .gitignore            # Git ignore patterns
```

### Recommended Language Structure

**For Python:**
```
src/
├── __init__.py
├── rsa_core.py           # Core RSA algorithms
├── key_generation.py     # Key pair generation
├── encryption.py         # Encryption operations
├── decryption.py         # Decryption operations
├── signature.py          # Digital signatures
├── padding.py            # Padding schemes (OAEP, PSS)
└── utils.py              # Helper functions
```

**For JavaScript/TypeScript:**
```
src/
├── index.ts
├── core/
│   ├── rsa.ts
│   └── math.ts
├── crypto/
│   ├── encrypt.ts
│   ├── decrypt.ts
│   └── sign.ts
└── utils/
    └── helpers.ts
```

**For Java:**
```
src/main/java/com/project/rsa/
├── RSA.java
├── KeyPair.java
├── Encryption.java
├── Decryption.java
└── Utils.java
```

---

## Development Workflows

### Initial Setup

1. **Determine the programming language** based on user requirements
2. **Create the directory structure** following the recommended pattern
3. **Initialize build tools**:
   - Python: `requirements.txt`, `setup.py`, or `pyproject.toml`
   - JavaScript: `package.json`
   - Java: `pom.xml` or `build.gradle`
   - C/C++: `CMakeLists.txt` or `Makefile`

### Git Workflow

**Branch Naming**: Always work on branches starting with `claude/`
- Example: `claude/claude-md-mikxwpwuw3r89ytr-01BkJR38JAPb4WngJyfK1CKQ`

**Commit Messages**:
```
<type>: <subject>

<body>

Types:
- feat: New feature
- fix: Bug fix
- docs: Documentation changes
- test: Adding tests
- refactor: Code refactoring
- perf: Performance improvements
- style: Code style changes
```

**Push Commands**:
```bash
git push -u origin <branch-name>
```

Always retry network failures up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

---

## Key Conventions

### Code Quality Standards

1. **Security First**
   - NEVER implement custom cryptographic primitives without security review
   - Use established cryptographic libraries when possible
   - Avoid timing attacks in implementation
   - Validate all inputs rigorously
   - Handle errors securely (no information leakage)

2. **Testing Requirements**
   - Unit tests for all cryptographic functions
   - Test vectors from standards (RFC, NIST)
   - Edge case testing (invalid keys, malformed data)
   - Performance benchmarks
   - Security property tests

3. **Documentation**
   - Document mathematical foundations
   - Explain security assumptions
   - Provide usage examples
   - Document key size recommendations
   - Include performance characteristics

### RSA-Specific Best Practices

#### Key Generation
- **Minimum key size**: 2048 bits (4096 recommended for long-term security)
- Use secure random number generation
- Validate prime numbers properly
- Follow FIPS 186-4 or newer standards

#### Encryption
- **Never use textbook RSA** (raw RSA without padding)
- Use OAEP (Optimal Asymmetric Encryption Padding)
- Limit plaintext size to key size minus padding overhead
- Consider hybrid encryption for large messages

#### Digital Signatures
- Use PSS (Probabilistic Signature Scheme) padding
- Hash messages before signing
- Validate signatures in constant time
- Follow PKCS#1 v2.2 or newer

#### Padding Schemes
- OAEP for encryption (with SHA-256 or better)
- PSS for signatures (with SHA-256 or better)
- NEVER implement PKCS#1 v1.5 for new systems

### Common Security Pitfalls to Avoid

❌ **DON'T**:
- Implement textbook RSA
- Use small key sizes (<2048 bits)
- Reuse the same random values
- Expose timing information
- Skip input validation
- Roll your own crypto primitives
- Use deprecated padding schemes
- Ignore error conditions

✅ **DO**:
- Use established cryptographic libraries
- Implement proper padding (OAEP/PSS)
- Use secure random number generation
- Validate all inputs
- Implement constant-time operations where needed
- Follow current standards (NIST, RFC)
- Include comprehensive tests
- Document security assumptions

---

## Code Style Guidelines

### General Principles
- **Simplicity**: Keep implementations clear and understandable
- **No Over-Engineering**: Implement only requested features
- **Security**: Prioritize security over performance
- **Testability**: Write testable, modular code

### Naming Conventions

**Python:**
```python
# Classes: PascalCase
class RSAKeyPair:
    pass

# Functions: snake_case
def generate_key_pair(key_size: int) -> RSAKeyPair:
    pass

# Constants: UPPER_SNAKE_CASE
DEFAULT_KEY_SIZE = 2048
```

**JavaScript/TypeScript:**
```typescript
// Classes: PascalCase
class RSAKeyPair {
}

// Functions: camelCase
function generateKeyPair(keySize: number): RSAKeyPair {
}

// Constants: UPPER_SNAKE_CASE
const DEFAULT_KEY_SIZE = 2048;
```

**Java:**
```java
// Classes: PascalCase
public class RSAKeyPair {
}

// Methods: camelCase
public RSAKeyPair generateKeyPair(int keySize) {
}

// Constants: UPPER_SNAKE_CASE
public static final int DEFAULT_KEY_SIZE = 2048;
```

---

## Testing Strategy

### Test Categories

1. **Unit Tests**
   - Individual function correctness
   - Edge cases and error handling
   - Input validation

2. **Integration Tests**
   - End-to-end encryption/decryption
   - Signature generation and verification
   - Key import/export

3. **Security Tests**
   - Test vectors from standards
   - Known answer tests
   - Fault injection tests

4. **Performance Tests**
   - Encryption/decryption speed
   - Key generation time
   - Memory usage

### Test Data
Include test vectors from:
- NIST cryptographic algorithm validation
- RFC specifications
- PKCS standards
- Custom edge cases

---

## Dependencies and Libraries

### Recommended Cryptographic Libraries

**Python:**
- `cryptography` (recommended)
- `pycryptodome`
- `rsa` (for reference)

**JavaScript/Node.js:**
- `node:crypto` (built-in)
- `node-forge`
- `crypto-browserify` (for browser)

**Java:**
- Java Cryptography Architecture (JCA)
- Bouncy Castle
- `java.security` package

**C/C++:**
- OpenSSL
- libsodium
- Botan

### Build and Development Tools

**Python:**
```
# requirements.txt
pytest>=7.0.0
pytest-cov>=4.0.0
black>=23.0.0
mypy>=1.0.0
cryptography>=41.0.0
```

**JavaScript:**
```json
{
  "devDependencies": {
    "jest": "^29.0.0",
    "typescript": "^5.0.0",
    "eslint": "^8.0.0"
  }
}
```

---

## AI Assistant Guidelines

### When Working on This Codebase

1. **Always Read Before Modifying**
   - Read existing files before making changes
   - Understand the current implementation
   - Check for existing tests

2. **Security Analysis**
   - Review code for common vulnerabilities
   - Check for timing attacks
   - Validate cryptographic operations
   - Ensure proper error handling

3. **Task Management**
   - Use TodoWrite tool for multi-step tasks
   - Break down complex implementations
   - Track progress clearly

4. **Documentation**
   - Update CLAUDE.md when adding new patterns
   - Document security-critical decisions
   - Explain cryptographic choices

5. **Testing**
   - Write tests before or alongside implementation
   - Include test vectors
   - Verify security properties

### Common RSA Implementation Tasks

**Task: Generate RSA Key Pair**
1. Choose key size (2048/4096 bits)
2. Generate random primes p and q
3. Compute n = p × q
4. Compute φ(n) = (p-1)(q-1)
5. Choose public exponent e (typically 65537)
6. Compute private exponent d = e⁻¹ mod φ(n)
7. Return (n, e) and (n, d)

**Task: Encrypt with RSA-OAEP**
1. Validate key size
2. Check message length
3. Apply OAEP padding
4. Perform modular exponentiation
5. Return ciphertext

**Task: Sign with RSA-PSS**
1. Hash the message
2. Apply PSS padding
3. Perform modular exponentiation
4. Return signature

---

## Performance Considerations

### Key Size Impact
- 2048-bit: Faster, sufficient for most use cases
- 4096-bit: Slower, recommended for long-term security

### Optimization Strategies
1. Use Chinese Remainder Theorem (CRT) for private key operations
2. Cache computed values where appropriate
3. Use efficient modular exponentiation
4. Consider hardware acceleration

### Benchmarking
Always benchmark cryptographic operations:
- Key generation time
- Encryption/decryption throughput
- Signature generation/verification speed
- Memory footprint

---

## Common Issues and Solutions

### Issue: Slow Key Generation
**Solution**: Use probabilistic primality testing (Miller-Rabin) instead of deterministic methods

### Issue: Message Too Long Error
**Solution**: Implement hybrid encryption (RSA + AES) for large messages

### Issue: Timing Attacks
**Solution**: Use constant-time operations for private key operations

### Issue: Padding Oracle Attacks
**Solution**: Never use PKCS#1 v1.5 padding; always use OAEP

---

## Resources and References

### Standards and Specifications
- **PKCS #1 v2.2**: RSA Cryptography Standard
- **RFC 8017**: PKCS #1 v2.2 specification
- **FIPS 186-5**: Digital Signature Standard
- **NIST SP 800-56B**: Key establishment using RSA

### Educational Resources
- "Introduction to Modern Cryptography" by Katz and Lindell
- "Cryptography Engineering" by Ferguson, Schneier, and Kohno
- NIST Cryptographic Toolkit
- OWASP Cryptographic Storage Cheat Sheet

### Security Guidelines
- OWASP Top 10 for cryptographic failures
- CWE-327: Use of broken cryptography
- NIST guidelines for key management

---

## Environment Information

**Current Branch**: `claude/claude-md-mikxwpwuw3r89ytr-01BkJR38JAPb4WngJyfK1CKQ`
**Remote**: `http://local_proxy@127.0.0.1:43811/git/artnad21-cpu/rsa`
**Platform**: Linux
**Git Status**: Clean (no commits yet)

---

## Getting Started Checklist

When starting work on this repository:

- [ ] Determine programming language
- [ ] Create directory structure
- [ ] Initialize build configuration
- [ ] Add .gitignore file
- [ ] Create README.md
- [ ] Set up testing framework
- [ ] Add cryptographic library dependencies
- [ ] Implement core RSA functionality
- [ ] Write comprehensive tests
- [ ] Add usage examples
- [ ] Document security considerations
- [ ] Add benchmarking suite

---

## Notes for AI Assistants

**Critical Reminders:**
1. Never implement cryptography without understanding security implications
2. Always use established libraries for production code
3. Test thoroughly with standard test vectors
4. Document all security assumptions
5. Validate all inputs
6. Handle errors securely
7. Use proper padding schemes
8. Follow current standards and best practices

**When in Doubt:**
- Ask the user for clarification
- Reference established standards
- Prefer library implementations over custom code
- Prioritize security over performance
- Document security trade-offs

---

**Last Updated**: 2025-11-29
**Document Version**: 1.0.0
**Maintained By**: AI Assistant (Claude)
