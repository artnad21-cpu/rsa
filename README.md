# RSA Cryptography Project

A comprehensive RSA cryptography implementation and utilities.

## Overview

This repository contains an implementation of RSA (Rivest-Shamir-Adleman) public-key cryptography, including key generation, encryption/decryption, and digital signatures.

## Features

- RSA key pair generation
- Encryption and decryption using RSA-OAEP
- Digital signatures using RSA-PSS
- Secure padding schemes
- Comprehensive test suite
- Performance benchmarks

## Security Notice

⚠️ **Important**: This implementation should be thoroughly reviewed and tested before use in production environments. For production systems, consider using established cryptographic libraries.

## Getting Started

### Prerequisites

(To be determined based on implementation language)

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd rsa

# Install dependencies
# (Language-specific installation instructions to be added)
```

### Usage

```
# Example usage to be added based on implementation
```

## Project Structure

```
rsa/
├── src/           # Source code
├── tests/         # Test files
├── docs/          # Documentation
├── examples/      # Usage examples
├── CLAUDE.md      # AI assistant guide
└── README.md      # This file
```

## Development

This project follows secure development practices for cryptographic software:

- All cryptographic operations use proper padding schemes
- Input validation is performed rigorously
- Tests include standard test vectors
- Code is reviewed for timing attacks and other vulnerabilities

For detailed development guidelines, see [CLAUDE.md](CLAUDE.md).

## Testing

```bash
# Run tests
# (Test commands to be added)
```

## Security Considerations

- **Key Size**: Minimum 2048 bits, 4096 bits recommended for long-term security
- **Padding**: Always use OAEP for encryption, PSS for signatures
- **Random Number Generation**: Uses cryptographically secure random sources
- **Standards Compliance**: Follows PKCS#1 v2.2, FIPS 186-5

## Contributing

1. Create a feature branch
2. Make your changes
3. Add tests
4. Ensure all tests pass
5. Submit a pull request

## References

- [PKCS #1 v2.2: RSA Cryptography Standard](https://www.rfc-editor.org/rfc/rfc8017)
- [FIPS 186-5: Digital Signature Standard](https://csrc.nist.gov/publications/detail/fips/186/5/final)
- [NIST Cryptographic Standards](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines)

## License

(License to be added)

## Authors

(Authors to be added)

## Acknowledgments

- RSA algorithm by Rivest, Shamir, and Adleman
- OAEP padding by Bellare and Rogaway
- PSS signature scheme by Bellare and Rogaway
