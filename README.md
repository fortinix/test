# 🔐 Security Audit Report

## 📌 Project Overview
- **Project name:** OCR FR Fillon Engine (DSN Parser/Reader)
- **Tech stack:** 
  - Backend: Python 3.10, Flask 3.0.0, FastAPI 0.111.0, SQLAlchemy, PySpark
  - Frontend: Vue.js 2.6.14, Bootstrap-Vue, Axios
  - Database: MariaDB/MySQL, Elasticsearch
  - Storage: MinIO (S3-compatible)
  - Authentication: Keycloak
  - Infrastructure: Docker, Docker Compose
- **Audit date:** February 4, 2026

---

## 🚨 Vulnerabilities Summary

| ID | Severity | Vulnerability | File |
|----|---------|---------------|------|
| VULN-001 | Critical | Hardcoded Database Credentials | `dsn-parser-api/src/config.py`, `backend/src/config.py`, `dsn-reader-backend/src/app/config.py` |
| VULN-002 | Critical | Hardcoded Secret Keys | `dsn-parser-api/src/config.py`, `backend/src/config.py` |
| VULN-003 | Critical | Hardcoded MinIO Credentials | Multiple config files |
| VULN-004 | Critical | Hardcoded Elasticsearch Credentials | `backend/src/config.py`, `dsn-reader-backend/src/app/config.py` |
| VULN-005 | Critical | Hardcoded Keycloak Admin Credentials | `backend/src/config.py` |
| VULN-006 | High | Missing Authentication on Critical Endpoints | `backend/src/app/fillon/api.py` |
| VULN-007 | High | CSRF Protection Bypass | `dsn-parser-api/src/api/__init__.py` |
| VULN-008 | High | Overly Permissive CORS with Credentials | `dsn-reader-backend/src/app/run.py` |
| VULN-009 | High | TLS/SSL Certificate Verification Disabled | `dsn-reader-backend/src/app/clients/es_client.py`, multiple MinIO clients |
| VULN-010 | High | Privileged Docker Containers | `deploy/docker-compose.yml`, `deploy/docker-compose-local.yml` |
| VULN-011 | Medium | Exposed Database Credentials in Docker Compose | `deploy/docker-compose-local.yml` |
| VULN-012 | Medium | Flask Debug Mode / Binding to 0.0.0.0 | `dsn-parser-api/src/app.py`, `backend/src/run.py` |
| VULN-013 | Medium | Weak CSRF Session Key | `dsn-parser-api/src/config.py`, `backend/src/config.py` |
| VULN-014 | Medium | Missing Rate Limiting | All API endpoints |
| VULN-015 | Medium | Insufficient File Validation | `backend/src/app/fillon/api.py` |
| VULN-016 | Medium | Potential Path Traversal | `backend/src/app/fillon/services.py` |
| VULN-017 | Medium | Information Disclosure in Error Messages | Multiple files |
| VULN-018 | Low | Missing Security Headers | Frontend and backend |
| VULN-019 | Low | Outdated Dependencies with Known Vulnerabilities | `requirements.txt`, `package.json` |
| VULN-020 | Low | Exposed phpMyAdmin/Adminer | `deploy/docker-compose-local.yml` |
| VULN-021 | Medium | Zip Slip Vulnerability Potential | `dsn-parser-api/src/services/impl/dsn_process_file_service.py` |
| VULN-022 | Medium | Insecure MinIO Connection | Multiple MinIO client initializations |
| VULN-023 | Low | Verbose Logging of Sensitive Data | Multiple logger usages |

---

## 🧨 Detailed Findings

### [VULN-001] Hardcoded Database Credentials
**Severity:** Critical  
**Category:** OWASP A07:2021 - Identification and Authentication Failures

#### 📍 Affected File(s)
- `dsn-parser-api/src/config.py`
- `backend/src/config.py`
- `dsn-reader-backend/src/app/config.py`

#### 🧠 Description
Database credentials are hardcoded as default values in configuration files. Even though environment variables can override them, the default values expose sensitive credentials in the source code repository.

#### 🎯 Attack Scenario
1. Attacker gains access to the source code repository (public leak, insider threat, or misconfigured access)
2. Attacker extracts the hardcoded credentials
3. Attacker connects to the database if exposed or accessible from their network
4. Full database compromise including all DSN data and user information

#### 💥 Vulnerable Code

```python
# dsn-parser-api/src/config.py
DB_USERNAME = os.getenv("DB_USERNAME", "root")
DB_PWD = os.getenv("DB_PWD", "root")
DB_HOST = os.getenv("DB_HOST", "localhost")
DB_PORT = os.getenv("DB_PORT", "13107")
DB_NAME = os.getenv("DB_NAME", "dsn-parameters")
```

```python
# backend/src/config.py
DB_USERNAME = os.getenv("DB_USERNAME", "root")
DB_HOST = os.getenv("DB_HOST", "localhost")
DB_PWD = os.getenv("DB_PWD", "root")
```

#### 🛡️ Mitigation & Recommendations
- Remove all hardcoded default credentials
- Use environment variables without fallback values for production
- Implement a secrets management solution (HashiCorp Vault, AWS Secrets Manager)
- Use `.env.example` files with placeholder values for documentation
- Ensure credentials are rotated regularly

```python
# Secure approach - fail if not configured
DB_USERNAME = os.environ["DB_USERNAME"]  # Will raise KeyError if not set
DB_PWD = os.environ["DB_PWD"]
```

---

### [VULN-002] Hardcoded Secret Keys
**Severity:** Critical  
**Category:** OWASP A02:2021 - Cryptographic Failures

#### 📍 Affected File(s)
- `dsn-parser-api/src/config.py`
- `backend/src/config.py`

#### 🧠 Description
Flask SECRET_KEY and CSRF_SESSION_KEY are hardcoded with weak, guessable values. These keys are used for session signing, CSRF token generation, and cookie security.

#### 🎯 Attack Scenario
1. Attacker discovers the hardcoded secret key from source code
2. Attacker forges session cookies to impersonate any user
3. Attacker bypasses CSRF protection to perform cross-site request forgery attacks
4. Complete authentication bypass and session hijacking

#### 💥 Vulnerable Code

```python
# dsn-parser-api/src/config.py
CSRF_SESSION_KEY = "somethingimpossibletoguess"
SECRET_KEY = "somethingimpossibletoguess"
```

```python
# backend/src/config.py
SECRET_KEY = 'FillonSecretKey'
CSRF_SESSION_KEY = "somethingimpossibletoguess"
```

#### 🛡️ Mitigation & Recommendations
- Generate cryptographically secure random keys (at least 256 bits)
- Store secret keys in environment variables or secrets manager
- Never commit secret keys to version control
- Rotate keys periodically

```python
# Secure approach
import secrets
SECRET_KEY = os.environ.get("SECRET_KEY") or secrets.token_hex(32)
CSRF_SESSION_KEY = os.environ.get("CSRF_SESSION_KEY") or secrets.token_hex(32)
```

---

### [VULN-003] Hardcoded MinIO Credentials
**Severity:** Critical  
**Category:** OWASP A07:2021 - Identification and Authentication Failures

#### 📍 Affected File(s)
- `dsn-parser-api/src/config.py`
- `backend/src/config.py`
- `dsn-reader-backend/src/app/config.py`

#### 🧠 Description
MinIO access keys and secret keys are hardcoded with default values, exposing object storage credentials.

#### 🎯 Attack Scenario
1. Attacker obtains source code access
2. Extracts MinIO credentials (`minio` / `M1n10//123`)
3. Connects to MinIO server if network accessible
4. Accesses, modifies, or deletes all stored DSN files and parameters

#### 💥 Vulnerable Code

```python
# dsn-parser-api/src/config.py
MINIO_URL = os.getenv('MINIO_URL', '10.0.4.131:12222')
MINIO_ACCESS_KEY = os.getenv('MINIO_ACCESS_KEY', 'minio')
MINIO_SECRET_KEY = os.getenv('MINIO_SECRET_KEY', 'M1n10//123')
```

```python
# dsn-reader-backend/src/app/config.py
MINIO_ACCESS_KEY = os.getenv('MINIO_ACCESS_KEY', 'minio')
MINIO_SECRET_KEY = os.getenv('MINIO_SECRET_KEY', 'M1n10//123')
```

#### 🛡️ Mitigation & Recommendations
- Remove hardcoded default credentials
- Use strong, randomly generated access keys
- Implement IAM policies for MinIO bucket access
- Store credentials in secrets manager
- Enable MinIO audit logging

---

### [VULN-004] Hardcoded Elasticsearch Credentials
**Severity:** Critical  
**Category:** OWASP A07:2021 - Identification and Authentication Failures

#### 📍 Affected File(s)
- `backend/src/config.py`
- `dsn-reader-backend/src/app/config.py`
- `deploy/docker-compose-local.yml`

#### 🧠 Description
Elasticsearch usernames and passwords are hardcoded, including in docker-compose files that may be committed to version control.

#### 🎯 Attack Scenario
1. Attacker finds hardcoded credentials (`test_user` / `WgC4kGs7zHTD4UU`)
2. Connects to Elasticsearch cluster
3. Reads all indexed logs and user activity data
4. Potentially modifies or deletes audit logs to cover tracks

#### 💥 Vulnerable Code

```python
# dsn-reader-backend/src/app/config.py
ES_USERNAME = os.getenv("ES_USERNAME", "test_user")
ES_PASSWORD = os.getenv("ES_PASSWORD", "WgC4kGs7zHTD4UU")
```

```yaml
# deploy/docker-compose-local.yml
- ES_USERNAME=test_user
- ES_PASSWORD=WgC4kGs7zHTD4UU
```

#### 🛡️ Mitigation & Recommendations
- Remove hardcoded credentials from all files
- Use environment variable injection at deployment time
- Implement Elasticsearch X-Pack security features
- Use API keys instead of username/password where possible
- Enable Elasticsearch audit logging

---

### [VULN-005] Hardcoded Keycloak Admin Credentials
**Severity:** Critical  
**Category:** OWASP A07:2021 - Identification and Authentication Failures

#### 📍 Affected File(s)
- `backend/src/config.py`

#### 🧠 Description
Keycloak administrator credentials are hardcoded, which could allow an attacker to gain administrative access to the identity provider.

#### 🎯 Attack Scenario
1. Attacker extracts Keycloak admin credentials from source
2. Logs into Keycloak admin console
3. Creates new admin users, modifies roles and permissions
4. Complete takeover of authentication/authorization system

#### 💥 Vulnerable Code

```python
# backend/src/config.py
KEYCLOAK_ADMIN_USER = os.getenv("PAYREGUL_KEYCLOAK_ADMIN", "payregul-admin-user")
KEYCLOAK_ADMIN_PASSWORD = os.getenv("PAYREGUL_KEYCLOAK_PASSWORD", "payregul-admin-user")
```

#### 🛡️ Mitigation & Recommendations
- Never hardcode admin credentials
- Use service accounts with minimal required permissions
- Implement credential rotation
- Enable MFA for admin accounts
- Use Keycloak's admin API with short-lived tokens

---

### [VULN-006] Missing Authentication on Critical Endpoints
**Severity:** High  
**Category:** OWASP A01:2021 - Broken Access Control

#### 📍 Affected File(s)
- `backend/src/app/fillon/api.py`

#### 🧠 Description
Several administrative endpoints that perform file cleanup and authority updates lack authentication. These endpoints can be accessed by anyone who can reach the server.

#### 🎯 Attack Scenario
1. Attacker discovers unauthenticated endpoints
2. Calls `/api/fillon/clean-inputs` to delete all input files
3. Calls `/api/fillon/clean-results` to delete all result files
4. Calls `/api/fillon/update_expired_authorities` to manipulate user permissions
5. Denial of service through data deletion

#### 💥 Vulnerable Code

```python
# backend/src/app/fillon/api.py

@mod.route('/clean-inputs', methods=['delete'])
def clean_inputs(*args, **kwargs):
    response, status_code = delete_timeout_files(minio_client)
    return response, status_code


@mod.route('/clean-results', methods=['delete'])
def clean_results(*args, **kwargs):
    response, status_code = delete_results_files()
    return response, status_code


@mod.route('/update_expired_authorities', methods=['PUT'])
def update_authorities(*args, **kwargs):
    response, status_code = update_expired_authorities()
    return response, status_code
```

#### 🛡️ Mitigation & Recommendations
- Add `@check_token` decorator to all sensitive endpoints
- Implement role-based access control (admin-only)
- Add IP allowlisting for internal service endpoints
- Implement API key authentication for worker endpoints
- Add audit logging for administrative actions

```python
# Secure approach
@mod.route('/clean-inputs', methods=['delete'])
@check_token(keycloak_client=keycloak_openid)
@require_admin_role
def clean_inputs(*args, **kwargs):
    # Verify caller is admin or internal service
    response, status_code = delete_timeout_files(minio_client)
    return response, status_code
```

---

### [VULN-007] CSRF Protection Bypass
**Severity:** High  
**Category:** OWASP A01:2021 - Broken Access Control

#### 📍 Affected File(s)
- `dsn-parser-api/src/api/__init__.py`

#### 🧠 Description
CSRF protection is explicitly disabled for the entire DSN blueprint, leaving file upload and processing endpoints vulnerable to cross-site request forgery attacks.

#### 🎯 Attack Scenario
1. Attacker creates malicious webpage
2. Victim (authenticated user) visits attacker's page
3. Malicious JavaScript automatically submits forged requests to DSN API
4. Files are uploaded or processed without user's knowledge
5. Potential data exfiltration or manipulation

#### 💥 Vulnerable Code

```python
# dsn-parser-api/src/api/__init__.py

csrf = CSRFProtect()

def create_app():
    # ... app setup ...
    csrf.init_app(app_v)
    
    # CSRF explicitly disabled for DSN endpoints!
    csrf.exempt(dsn)
    app_v.register_blueprint(dsn)
```

#### 🛡️ Mitigation & Recommendations
- Remove the CSRF exemption
- Implement CSRF tokens for all state-changing requests
- Use SameSite cookie attribute (Strict or Lax)
- Validate Origin and Referer headers
- For API endpoints, use token-based authentication (which is inherently CSRF-resistant)

---

### [VULN-008] Overly Permissive CORS with Credentials
**Severity:** High  
**Category:** OWASP A05:2021 - Security Misconfiguration

#### 📍 Affected File(s)
- `dsn-reader-backend/src/app/run.py`

#### 🧠 Description
CORS is configured to allow all origins (`*`) while also allowing credentials. This is a dangerous combination that can enable cross-origin attacks.

#### 🎯 Attack Scenario
1. Attacker hosts malicious website
2. Victim visits attacker's site while authenticated to the application
3. Malicious JavaScript makes cross-origin requests with credentials
4. Attacker receives responses containing sensitive data
5. Session tokens and user data exposed

#### 💥 Vulnerable Code

```python
# dsn-reader-backend/src/app/run.py

_app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
    allow_credentials=True,  # Dangerous with allow_origins=["*"]
    expose_headers=["Content-Disposition"]
)
```

#### 🛡️ Mitigation & Recommendations
- Specify explicit allowed origins instead of wildcard
- Remove `allow_credentials=True` if using wildcard origins
- Implement origin validation logic
- Use environment-specific CORS configuration

```python
# Secure approach
ALLOWED_ORIGINS = os.environ.get("ALLOWED_ORIGINS", "").split(",")

_app.add_middleware(
    CORSMiddleware,
    allow_origins=ALLOWED_ORIGINS,  # Explicit list
    allow_methods=["GET", "POST"],  # Only needed methods
    allow_headers=["Authorization", "Content-Type"],
    allow_credentials=True,
)
```

---

### [VULN-009] TLS/SSL Certificate Verification Disabled
**Severity:** High  
**Category:** OWASP A02:2021 - Cryptographic Failures

#### 📍 Affected File(s)
- `dsn-reader-backend/src/app/clients/es_client.py`
- `dsn-reader-backend/src/app/clients/minio_client.py`
- `backend/src/app/fillon/api.py`

#### 🧠 Description
TLS certificate verification is disabled for Elasticsearch and MinIO connections, making the application vulnerable to man-in-the-middle attacks.

#### 🎯 Attack Scenario
1. Attacker positions themselves between application and backend services
2. Presents fake/self-signed certificates
3. Intercepts all traffic including credentials and sensitive DSN data
4. Can modify data in transit without detection

#### 💥 Vulnerable Code

```python
# dsn-reader-backend/src/app/clients/es_client.py
self.client = AsyncElasticsearch(
    hosts=hosts,
    http_auth=http_auth,
    verify_certs=False,  # Disables certificate verification!
)
```

```python
# dsn-reader-backend/src/app/clients/minio_client.py
minio_repo = MinioRepo(MINIO_URL, access_key=MINIO_ACCESS_KEY, 
                       secret_key=MINIO_SECRET_KEY, secure=False)
```

```python
# backend/src/app/fillon/api.py
minio_client = Minio(
    MINIO_URL,
    access_key=MINIO_ACCESS_KEY,
    secret_key=MINIO_SECRET_KEY,
    secure=False  # No TLS!
)
```

#### 🛡️ Mitigation & Recommendations
- Enable TLS certificate verification in production
- Use proper CA certificates
- Configure certificate paths in environment variables
- Use mutual TLS (mTLS) for service-to-service communication

---

### [VULN-010] Privileged Docker Containers
**Severity:** High  
**Category:** OWASP A05:2021 - Security Misconfiguration

#### 📍 Affected File(s)
- `deploy/docker-compose.yml`
- `deploy/docker-compose-local.yml`

#### 🧠 Description
Multiple containers are running in privileged mode, granting them full access to the host system's capabilities.

#### 🎯 Attack Scenario
1. Attacker exploits vulnerability in containerized application
2. Due to privileged mode, attacker can escape container
3. Full access to host system including other containers
4. Complete infrastructure compromise

#### 💥 Vulnerable Code

```yaml
# deploy/docker-compose.yml
fr-fillon-engine-db:
  image: mariadb:11.3.2
  privileged: true  # Dangerous!

dsn-reader-backend:
  privileged: true  # Dangerous!
```

```yaml
# deploy/docker-compose-local.yml
fr-fillon-engine-db:
  privileged: true
```

#### 🛡️ Mitigation & Recommendations
- Remove `privileged: true` from all containers
- Use specific capabilities if needed (`cap_add` instead of privileged)
- Implement security profiles (seccomp, AppArmor)
- Use read-only root filesystems where possible
- Run containers as non-root users

```yaml
# Secure approach
services:
  fr-fillon-engine-db:
    image: mariadb:11.3.2
    # Remove privileged: true
    security_opt:
      - no-new-privileges:true
    read_only: true
    user: "1000:1000"
```

---

### [VULN-011] Exposed Database Credentials in Docker Compose
**Severity:** Medium  
**Category:** OWASP A05:2021 - Security Misconfiguration

#### 📍 Affected File(s)
- `deploy/docker-compose.yml`
- `deploy/docker-compose-local.yml`

#### 🧠 Description
Database root passwords are hardcoded in docker-compose files which are likely committed to version control.

#### 🎯 Attack Scenario
1. Attacker accesses repository
2. Finds database root password (`root`)
3. If database port is exposed, connects directly
4. Full database access with root privileges

#### 💥 Vulnerable Code

```yaml
# deploy/docker-compose-local.yml
environment:
  - MYSQL_ROOT_PASSWORD=root
  - DB_PWD=root
```

#### 🛡️ Mitigation & Recommendations
- Use Docker secrets or external secrets management
- Use environment variable files not committed to VCS
- Generate random passwords at deployment time
- Restrict database port exposure

---

### [VULN-012] Flask Debug Mode / Binding to 0.0.0.0
**Severity:** Medium  
**Category:** OWASP A05:2021 - Security Misconfiguration

#### 📍 Affected File(s)
- `dsn-parser-api/src/app.py`
- `backend/src/run.py`
- `dsn-reader-backend/src/app/run.py`

#### 🧠 Description
Flask applications are binding to all interfaces (`0.0.0.0`) which, combined with potential debug mode, can expose development features in production.

#### 🎯 Attack Scenario
1. Application exposed on all network interfaces
2. If debug mode enabled, Werkzeug debugger is accessible
3. Attacker can execute arbitrary Python code via debugger
4. Remote code execution

#### 💥 Vulnerable Code

```python
# dsn-parser-api/src/app.py
if __name__ == '__main__':
    app.run("0.0.0.0")

# backend/src/run.py
if __name__ == "__main__":
    app.run("0.0.0.0")

# dsn-reader-backend/src/app/run.py
uvicorn.run("app.run:app", host="0.0.0.0", reload=True)
```

#### 🛡️ Mitigation & Recommendations
- Never use Flask's development server in production
- Use production WSGI servers (gunicorn, uwsgi)
- Disable debug mode in production
- Bind to localhost unless behind reverse proxy

---

### [VULN-013] Weak CSRF Session Key
**Severity:** Medium  
**Category:** OWASP A02:2021 - Cryptographic Failures

#### 📍 Affected File(s)
- `dsn-parser-api/src/config.py`
- `backend/src/config.py`

#### 🧠 Description
CSRF session keys use predictable, guessable values making CSRF token forgery possible.

#### 💥 Vulnerable Code

```python
CSRF_SESSION_KEY = "somethingimpossibletoguess"
```

#### 🛡️ Mitigation & Recommendations
- Use cryptographically secure random keys
- Minimum 256-bit entropy
- Store in environment variables

---

### [VULN-014] Missing Rate Limiting
**Severity:** Medium  
**Category:** OWASP A04:2021 - Insecure Design

#### 📍 Affected File(s)
- All API endpoints

#### 🧠 Description
No rate limiting is implemented on any API endpoints, making the application vulnerable to brute force attacks and denial of service.

#### 🎯 Attack Scenario
1. Attacker sends thousands of requests per second
2. Resources exhausted, service becomes unavailable
3. Legitimate users cannot access the application

#### 🛡️ Mitigation & Recommendations
- Implement rate limiting middleware (Flask-Limiter, slowapi for FastAPI)
- Configure per-IP and per-user limits
- Implement exponential backoff for failed authentication
- Use API gateways with built-in rate limiting

```python
# Flask example
from flask_limiter import Limiter
limiter = Limiter(app, key_func=get_remote_address)

@app.route("/api/login")
@limiter.limit("5 per minute")
def login():
    pass
```

---

### [VULN-015] Insufficient File Validation
**Severity:** Medium  
**Category:** OWASP A03:2021 - Injection

#### 📍 Affected File(s)
- `backend/src/app/fillon/api.py`
- `dsn-reader-backend/src/app/dsn_reader/routers/calculate_kpis_api.py`

#### 🧠 Description
File uploads only validate extensions but do not verify file content, magic bytes, or perform malware scanning.

#### 🎯 Attack Scenario
1. Attacker uploads malicious file with allowed extension
2. File contains malware or exploit code
3. When processed, triggers vulnerability in parsing library
4. Remote code execution or system compromise

#### 💥 Vulnerable Code

```python
# backend/src/app/fillon/api.py
@mod.route('/upload', methods=['POST'])
def upload_file(*args, **kwargs):
    input_file = request.files.get('file')
    if not input_file or input_file.filename == "":
        return jsonify({"message": RESPONSE_MSGS["file_not_received"]}), 400
    elif not allowed_file(input_file.filename):  # Only checks extension!
        return jsonify({"message": RESPONSE_MSGS["extension_not_allowed"]}), 400
```

#### 🛡️ Mitigation & Recommendations
- Validate file magic bytes, not just extension
- Implement file size limits
- Scan uploaded files for malware
- Process files in sandboxed environments
- Use libraries like `python-magic` for content type detection

---

### [VULN-016] Potential Path Traversal
**Severity:** Medium  
**Category:** OWASP A01:2021 - Broken Access Control

#### 📍 Affected File(s)
- `backend/src/app/fillon/services.py`

#### 🧠 Description
File paths are constructed using user-influenced values without proper sanitization, potentially allowing path traversal attacks.

#### 🎯 Attack Scenario
1. Attacker manipulates filename parameter with `../` sequences
2. Application reads or writes to unintended locations
3. Access to sensitive system files or overwrite critical files

#### 💥 Vulnerable Code

```python
# backend/src/app/fillon/services.py
if os.path.exists(f"{RESOURCES_DIRECTORY}/{input_file.file_name}"):
    os.remove(f"{RESOURCES_DIRECTORY}/{input_file.file_name}")
```

#### 🛡️ Mitigation & Recommendations
- Use `os.path.basename()` to sanitize filenames
- Validate paths are within expected directories
- Use `pathlib` with strict path resolution
- Implement allowlist for valid characters in filenames

```python
# Secure approach
import os
from pathlib import Path

safe_filename = os.path.basename(input_file.file_name)
safe_path = Path(RESOURCES_DIRECTORY).resolve() / safe_filename

# Verify path is within expected directory
if not str(safe_path).startswith(str(Path(RESOURCES_DIRECTORY).resolve())):
    raise ValueError("Path traversal detected")
```

---

### [VULN-017] Information Disclosure in Error Messages
**Severity:** Medium  
**Category:** OWASP A09:2021 - Security Logging and Monitoring Failures

#### 📍 Affected File(s)
- Multiple files including `dsn-reader-backend/src/app/clients/es_client.py`

#### 🧠 Description
Detailed error messages including stack traces and internal details are returned to users, potentially revealing system information.

#### 💥 Vulnerable Code

```python
# dsn-reader-backend/src/app/clients/es_client.py
except Exception as e:
    raise HTTPException(
        status_code=500, 
        detail=f"Error executing Elasticsearch query: {str(e)}"  # Exposes internal error
    )
```

#### 🛡️ Mitigation & Recommendations
- Return generic error messages to users
- Log detailed errors server-side
- Implement centralized error handling
- Use error IDs for user reference while logging details internally

---

### [VULN-018] Missing Security Headers
**Severity:** Low  
**Category:** OWASP A05:2021 - Security Misconfiguration

#### 📍 Affected File(s)
- All HTTP response handlers

#### 🧠 Description
Security headers like Content-Security-Policy, X-Frame-Options, X-Content-Type-Options are not configured.

#### 🛡️ Mitigation & Recommendations
Add security headers:
- `Content-Security-Policy`
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Strict-Transport-Security`
- `X-XSS-Protection: 1; mode=block`
- `Referrer-Policy: strict-origin-when-cross-origin`

---

### [VULN-019] Outdated Dependencies with Known Vulnerabilities
**Severity:** Low  
**Category:** OWASP A06:2021 - Vulnerable and Outdated Components

#### 📍 Affected File(s)
- `dsn-parser-api/requirements.txt`
- `dsn-reader-backend/requirements.txt`
- `frontend/package.json`

#### 🧠 Description
Several dependencies are outdated and may contain known security vulnerabilities.

#### 💥 Vulnerable Code

```text
# dsn-parser-api/requirements.txt
cryptography==36.0.2  # Multiple CVEs in older versions
requests==2.27.1      # Outdated
python-keycloak==0.27.0  # Outdated
```

```json
// frontend/package.json
"axios": "^0.26.1",  // Older version
"vue": "^2.6.14",    // Vue 2 approaching EOL
```

#### 🛡️ Mitigation & Recommendations
- Run `pip-audit` for Python dependencies
- Run `npm audit` for JavaScript dependencies
- Update to latest stable versions
- Implement automated dependency scanning in CI/CD
- Subscribe to security advisories for used libraries

---

### [VULN-020] Exposed phpMyAdmin/Adminer
**Severity:** Low  
**Category:** OWASP A05:2021 - Security Misconfiguration

#### 📍 Affected File(s)
- `deploy/docker-compose-local.yml`

#### 🧠 Description
Database management tools (phpMyAdmin, Adminer) are exposed on public ports, potentially accessible if deployed in production.

#### 💥 Vulnerable Code

```yaml
phpmyadmin:
  ports:
    - "13109:80"

adminer:
  ports:
    - "13110:8080"
```

#### 🛡️ Mitigation & Recommendations
- Remove database admin tools from production deployments
- Use separate compose files for development vs production
- If needed, access via SSH tunnel or VPN only
- Implement strong authentication and IP allowlisting

---

### [VULN-021] Zip Slip Vulnerability Potential
**Severity:** Medium  
**Category:** OWASP A03:2021 - Injection

#### 📍 Affected File(s)
- `dsn-parser-api/src/services/impl/dsn_process_file_service.py`

#### 🧠 Description
When extracting ZIP files, the code does not validate that extracted file paths don't escape the target directory.

#### 🎯 Attack Scenario
1. Attacker creates malicious ZIP with entries like `../../../etc/passwd`
2. Uploads ZIP to application
3. Extraction overwrites system files
4. Potential remote code execution or system compromise

#### 💥 Vulnerable Code

```python
# dsn-parser-api/src/services/impl/dsn_process_file_service.py
@staticmethod
def extracting_zip_content(input_zip):
    input_zip = ZipFile(input_zip)
    files, file_size = [], 0
    for name in input_zip.namelist():
        files.append((name, input_zip.read(name)))  # No path validation!
```

#### 🛡️ Mitigation & Recommendations
- Validate that extracted paths are within target directory
- Use secure extraction methods
- Reject entries with `..` path components

```python
# Secure approach
import os

def safe_extract(zip_file, target_dir):
    for name in zip_file.namelist():
        # Validate path
        target_path = os.path.join(target_dir, name)
        abs_target = os.path.abspath(target_path)
        if not abs_target.startswith(os.path.abspath(target_dir)):
            raise ValueError(f"Zip Slip detected: {name}")
```

---

### [VULN-022] Insecure MinIO Connection
**Severity:** Medium  
**Category:** OWASP A02:2021 - Cryptographic Failures

#### 📍 Affected File(s)
- `dsn-reader-backend/src/app/clients/minio_client.py`
- `dsn-parser-api/src/services/impl/minio_db_files_service.py`

#### 🧠 Description
MinIO connections are established without TLS encryption (`secure=False`), transmitting credentials and data in plaintext.

#### 💥 Vulnerable Code

```python
# dsn-reader-backend/src/app/clients/minio_client.py
minio_repo = MinioRepo(MINIO_URL, access_key=MINIO_ACCESS_KEY, 
                       secret_key=MINIO_SECRET_KEY, secure=False)
```

#### 🛡️ Mitigation & Recommendations
- Enable TLS for all MinIO connections
- Configure proper certificates
- Use environment variable to control secure mode

---

### [VULN-023] Verbose Logging of Sensitive Data
**Severity:** Low  
**Category:** OWASP A09:2021 - Security Logging and Monitoring Failures

#### 📍 Affected File(s)
- Multiple logging statements throughout codebase

#### 🧠 Description
Logger statements may inadvertently log sensitive information like file contents, user data, or error details that could be exploited.

#### 🛡️ Mitigation & Recommendations
- Review all logging statements
- Implement log sanitization
- Never log credentials, tokens, or PII
- Use structured logging with defined fields
- Implement log retention policies

---

## 📦 Dependency & Configuration Issues

### Outdated Python Dependencies

| Package | Current Version | Issue |
|---------|-----------------|-------|
| cryptography | 36.0.2 | Multiple CVEs, update to latest |
| requests | 2.27.1 | Outdated, update to 2.31+ |
| python-keycloak | 0.27.0 | Outdated |
| minio | 7.1.17 | Update to latest |

### Outdated JavaScript Dependencies

| Package | Current Version | Issue |
|---------|-----------------|-------|
| axios | 0.26.1 | Update to 1.x for security fixes |
| vue | 2.6.14 | Vue 2 EOL approaching, plan migration to Vue 3 |

### Docker Configuration Issues

1. **Privileged containers** - Remove `privileged: true` from all services
2. **Root user** - Containers should run as non-root
3. **Hardcoded credentials** - Use Docker secrets
4. **Exposed ports** - Restrict port bindings to localhost where possible

### CI/CD Security Issues

1. **SonarQube allow_failure: true** - Security scans should block deployments
2. **Missing SAST/DAST** - Add security scanning stages
3. **Missing dependency scanning** - Add pip-audit and npm audit

---

## 🏁 Recommendations Summary

### Immediate Actions (Critical)
1. Remove all hardcoded credentials from source code
2. Implement secrets management (Vault, AWS Secrets Manager)
3. Add authentication to unprotected endpoints
4. Enable TLS/SSL verification for all external connections
5. Remove privileged mode from Docker containers

### Short-term Actions (High)
1. Fix CORS configuration
2. Enable CSRF protection on all endpoints
3. Update outdated dependencies
4. Implement rate limiting
5. Add security headers

### Medium-term Actions
1. Implement comprehensive file validation
2. Add path traversal protection
3. Implement secure logging practices
4. Add SAST/DAST to CI/CD pipeline
5. Plan Vue 2 to Vue 3 migration

### Long-term Actions
1. Implement zero-trust architecture
2. Add mTLS for service-to-service communication
3. Implement comprehensive audit logging
4. Regular penetration testing
5. Security training for development team

---

*This audit was generated following OWASP Top 10 2021 guidelines and secure coding best practices.*
