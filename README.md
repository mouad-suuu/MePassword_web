# MePassword API — Zero-Knowledge Password Vault Backend

Backend API and dashboard for **MePassword**, a zero-knowledge password manager built with **Next.js (App Router)** and **TypeScript**, paired with the **[MePassword Browser Extension](https://github.com/mouad-suuu/mepassword-extension)**.

All sensitive vault entries are encrypted **client-side** using **RSA-4096** and **AES-256** before leaving the browser—the backend stores and syncs only ciphertext and public key metadata.

---

## Security Architecture

```mermaid
flowchart TD
    subgraph Client["Client Environment (Browser Extension)"]
        UI[/"User Interface"/]
        KG["Key Generation (RSA-4096 & AES-256)"]
        ENC["Local Encryption / Decryption"]
        BIO["Biometric / Session Unlock"]
        SKS["Protected Local Key Storage"]

        UI --> KG --> SKS
        UI --> BIO --> SKS
        SKS --> ENC
    end

    subgraph Backend["MePassword API (Next.js)"]
        SEC["Security Middleware (Auth Token + Replay Window)"]
        API["REST Endpoints (/passwords, /keys, /devices, /share)"]
        DB[("Encrypted Vault Store")]

        ENC -->|"HTTPS + X-Timestamp / X-Nonce / X-Signature"| SEC
        SEC --> API --> DB
    end
```

### Security Practices Implemented
- **Client-Side Zero-Knowledge Encryption:** Vault payloads are encrypted locally in the browser extension (RSA-4096 asymmetric key exchange + AES-256 symmetric encryption) so plaintext secrets never reach the server.
- **Replay-Attack Mitigation (`app/middleware/security.ts`):** Enforces signed security headers (`Authorization`, `X-Timestamp`, `X-Nonce`, `X-Signature`, `X-User-ID`) with a strict 5-minute request timestamp window.
- **Authenticated Token Validation (`app/middleware/auth.ts`, `validateAuthToken.ts`):** Token-gated access across vault, key, device, and sharing endpoints.
- **Multi-Device & Sharing Support:** Dedicated endpoints for device registration (`/api/devices`), public/encrypted key management (`/api/keys`), encrypted password sync (`/api/passwords`), and secure credential sharing (`/api/share`).

---

## API Endpoints

| Route | Responsibility |
| :--- | :--- |
| `/api/auth/token` | Issue and validate extension session tokens |
| `/api/passwords` | CRUD operations on encrypted vault records |
| `/api/keys` | User cryptographic key metadata retrieval & storage |
| `/api/devices` | Registered client device management |
| `/api/share` | Encrypted credential sharing between users |
| `/api/settings` | User security preferences & validation |

---

## Companion Repository

- **[mepassword-extension](https://github.com/mouad-suuu/mepassword-extension)** — Browser extension handling local key generation, client-side encryption/decryption, and autofill UI.

---

## Local Development

```bash
git clone git@github.com:mouad-suuu/mepassword-api.git
cd mepassword-api
npm install
npm run dev
```
