# Identity and Access Management (IAM) & Access Control Policy - NixEdge

## 1. Overview and Scope
NixEdge's access control strategy is built on the principle of least privilege. This policy applies to all systems and data assets owned or operated by NixEdge.

## 2. Production Asset Protection
- **Logical and Network Isolation**: All production assets, including financial databases, application instances, and sensitive configuration environments, are logically and physically isolated.
- **Secure Remote Access**: Remote access to production environments is strictly limited to authorized personnel via an authenticated **Virtual Private Network (VPN)**. All VPN connections are encrypted and monitored.
- **Direct Oversight**: Access to all production assets is controlled and audited directly by the Company Owner.

## 3. Mandatory Authentication Standards
- **Hardware-Based Multi-Factor Authentication (MFA)**: Multi-factor authentication is required for all access to the internal VPN and all critical systems that store or process sensitive financial data. NixEdge enforces the use of **hardware security keys (e.g., YubiKey)**. No alternative MFA methods (e.g., SMS, email) are permitted for critical system access.
- **Session Security and Authentication Layers**: Hardware MFA must be established *before* any sensitive data, administrative interfaces, or link sessions are surfaced. This ensures that identity is verified at the network perimeter.
- **Automated Session Management**: All active sessions for production assets and the internal VPN are automatically terminated after a defined period of inactivity.

## 4. User Identity Lifecycle Management
- **Centralized Identity Governance**: NixEdge utilizes centralized identity management where possible to control and audit access across its internal infrastructure.
- **Declarative Secrets with sops**: All identity-related secrets and credentials for deployed systems are managed using **sops** (Secrets Operations). This ensures that sensitive credentials for system access are encrypted in the codebase and only accessible during runtime.
- **Secure Server-Side Decryption**: For production servers, identity-related secrets are decrypted using the server's unique **SSH host key** at runtime, ensuring that secrets are never exposed in plaintext within the version control system.
- **Immediate De-provisioning**: Access to all company systems and data is revoked immediately upon termination of any contract or change in role.

## 5. Audit and Review
- **Access Logs and Monitoring**: Comprehensive logs are maintained for all authentication events and administrative actions within the production environment.
- **Periodic Access Review**: User access lists for all critical systems are reviewed periodically to ensure alignment with the principle of least privilege.
