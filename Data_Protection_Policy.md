# Data Protection & Encryption Policy - NixEdge

## 1. Objective and Scope
This policy outlines NixEdge’s commitment to the security and privacy of all personal and financial data stored and processed within its internal environments. This policy applies to all systems that handle, process, or store financial data.

## 2. Data Encryption In-Transit
- **Mandatory Transport Layer Security (TLS)**: NixEdge encrypts all data in-transit between its internal servers and external clients using **TLS 1.2 or higher**.
- **Secure Communication Defaults**: All web-based interfaces and application programming interfaces (APIs) are configured by default to reject any non-TLS connections.
- **Strong Cipher Suites**: Only strong, modern cipher suites (e.g., AES-GCM, CHACHA20) and modern key exchange mechanisms (e.g., ECDHE) are permitted for internal or external data transmission.

## 3. Data Encryption At-Rest
- **Robust Encryption Algorithm**: All sensitive financial data and configuration credentials are encrypted at-rest using **AES-256** or equivalent robust encryption.
- **Workstation Full Disk Encryption (FDE)**: NixEdge implements full-disk encryption on all employee workstations (e.g., laptops) using **ZFS native encryption**. This ensures that all data blocks, including file metadata and swap space, are encrypted at the filesystem level.
- **Server Data Security and Database Encryption**: Sensitive financial records stored within **PostgreSQL** on company-managed servers are encrypted at-rest. This ensures redundant protection of sensitive datasets without requiring manual interaction during the server boot process.
- **Key Lifecycle Management**: Encryption keys are managed securely with restricted access and follow established key rotation policies.

## 4. Secrets Management and Key Security
- **Declarative Secrets with sops**: All secrets, including API keys, database credentials, and certificates, are managed using **sops** (Secrets Operations).
- **Server-Side Decryption**: For deployed systems, secrets are encrypted at-rest within the version-controlled infrastructure code and are decrypted at runtime using the server's unique **SSH host key**. This allows for secure, automated deployments without manual key entry.
- **Modern Salted Hashing**: User passwords for internal application interfaces are stored using modern, computationally intensive hashing (e.g., Argon2 or BCrypt) with unique salts to prevent brute-force attacks.
- **Credential Rotation**: Administrative credentials and API keys are rotated periodically or upon suspected compromise to minimize potential exposure.

## 5. Secure Disposal and Media Sanitization
- **Data Disposal**: When sensitive data is no longer required, it is securely deleted using industry-standard sanitization methods to prevent data recovery.
- **Media Disposal**: Any physical storage media (e.g., hard drives, SSDs) used for storing sensitive data are physically destroyed or electronically wiped before disposal.
