# Attack on surface
## Web Application Attack Surface
The attack surface of a web application can be divided into three categories:
Server - forms, uploads, URL parameters, headers, cookies, API endpoints and software dependencies
Client - JavaScript, insecure browser storage, third-party scripts and exposed keys.
Person - Phishing, social engineering, password reset processes and consent screens.

BOLA - an application fails to verify whether a user is authorized to access a particular object.
Mass Assignment - an application allows users to modify fields that were not intended to be user-controlled.

# OWASP
OWASP (Open Web Application Security Project) is a non-profit foundation that works to improve software security.
The OWASP Top 10 is an awareness document representing the most critical security risks to web applications.

# Key Vulnerabilities
## SQL Injection (SQLi)
SQL injection occurs when untrusted user input is interpreted as part of an SQL command rather than ordinary data.

Cause - Concatenating user input directly into an SQL query.
Impact - Unauthorized access to database records and potentially sensitive information stored in other tables.
Mitigation - Parameterized queries

Parameterized queries use placeholders and allow the database driver to bind user input separately. This ensures that input is interpreted as data rather than executable SQL code.

## IDOR (Insecure Direct Object References)
IDOR occurs when an application provides direct access to an object through user-supplied input without performing the necessary authorized checks.
Example:
 A student is able to access another student's grades because the server does not verify ownership of the requested record.
Mitigation:
 - Perform server-side authorization checks on every request.
 - Verify that the authenticated user is authorized to access the requested object.
 - Return HTTP 403 when access is forbidden.
UUIDs (Universally Unique Identifiers) make object identifiers harder to guess but do not replace authorization checks.

## Path Traversal and Local file inclusion
Path traversal - occurs when user-controlled file paths allow access to files outside the intended directory.
LFI (Local File Inclusion) - Occurs when an application includes a local file based on untrusted user input, potentially resulting in unintended code execution.
Mitigation - Resolve file paths and verify that they remain inside the permitted root directory, or use a fixed mapping between permitted names and files.

## XSS Variants
Stored XSS - Malicious input is stored on the server and subsequently rendered to users.
Reflected XSS - Untrusted input is immediately returned in a response, such as a search result.
DOM XSS - Client-side JavaScript processes untrusted data insecurely.
Attribute Injection - Untrusted input alters HTML attributes and introduces unintended behavior.

### Session theft
XSS can expose session cookies or authentication tokens that are accessible to JavaScript.
A stolen session credential may allow someone to impersonate an authenticated user without knowing their password.

## JWT (JSON Web Token)
A signed JWT typically consists of three parts:
    header.payload.signature
their contents can be read, and a weak signing secret can undermine token authenticity.

## XSS Defense
Context-Aware Encoding - Encodes special characters before rendering them so that user input is interpreted as text instead of executable code. This is the primary defense.

HTTPOnly Cookies - Prevent JavaScript from directly reading protected session cookies. However, malicious scripts may still perform actions within the authenticated session.

CSP (Content Security Policy) - An HTTP header restricting which content and scripts the browser is permitted to load and execute.

## Broken authentication
Broken authentication commonly results from incorrect application logic or security configurations.

Common mistakes include weak password policies, unrestricted login attempts and session Ids stored in URLs, where they may appear in browser history and logs.

Mitigation - Multi-factor Authentication (MFA), standard authentication and session management libraries, and established cryptographic implementations.

# Authentication Beyond Passwords
## Delegated Identity
Instead of every application maintaining its own password database, an identity provider authenticates the user and provides the application with a token.
The application does not need to receive the user's password.

## OAuth 2.0
OAuth 2.0 is a framework for delegated authorization.
An access token allows an application to access an API on behalf of a user.
Scopes - Define which permissions or resources the application is authorized to access.

## OIDC (OpenID Connect)
OIDC adds an identity layer to OAuth 2.0
It provides a signed ID token containing information about the authenticated user's identity.

## SSO (Single Sign-On)
SSO allows multiple applications to trust the same identity provider, reducing the number of separate passwords and authentication systems.

## Federated Identity: Advantages and Disadvantages
Advantages:
 - Fewer passwords
 - Centralized access revocation
 - Supports passkeys
Disadvantages:
 - Dependence on a third party
 - Redirect URI vulnerabilities
 - Consent phishing

## Passkeys (WebAuthn)
Passkeys use public-key cryptography instead of shared passwords.
Private key - stored securely on the user's device or in a password manager.
Public key - stored by the server.
During authentication, the server sends a challenge that the user's device signs using the private key.
The passkey is bound to the website's origin, making traditional credential phishing significantly more difficult.

# Defensive Architecture
## How to build secure applications
Defense in depth - implement multiple layers of security. If one controls fails, another should continue protecting the system.
Least privilege - web servers and database accounts should only have the privileges necessary to perform their tasks.
Reduce the attack surface - minimize unnecessary dependencies, functionality and user input.
No security by Obscurity - hidden URLs and unlinked resources are not security controls. Access must be enforced through authorization.
Testing - identify vulnerabilities before they can cause security incidents.
OWASP Top 10 - use its recommendations as guidance when developing secure applications.








