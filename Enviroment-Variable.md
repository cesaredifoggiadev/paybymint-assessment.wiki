# 🔐 Environment Variable Management with Gitpod (Secrets)

This project is configured to work seamlessly with Gitpod, including secure handling of environment variables.

## ✅ Public vs Private Variables in Next.js

| Type       | Example                      | Available in Browser? | Usage                              |
|------------|------------------------------|------------------------|-------------------------------------|
| Public     | `NEXT_PUBLIC_API_URL`        | ✅ Yes                 | Frontend (React components)         |
| Private    | `PRIVATE_API_KEY`            | ❌ No                  | Server-side only (API, SSR, etc.)   |

---

## 🔧 Setting Up Secrets in Gitpod

### 1. Open Gitpod Preferences

Go to [https://gitpod.io/preferences](https://gitpod.io/preferences)  
→ Scroll down to **Environment Variables**

### 2. Add Your Secrets

Add variables as needed. Examples:

- `NEXT_PUBLIC_ETHTCA=0xAbC...123` *(exposed to frontend)*
- `NEXT_PRIVATE_KEY=xyz123456...` *(server-only)*

Optionally, restrict scope to your project:

---

## ⚙️ Propagating Variables in `.gitpod.yml`

Gitpod does **not** automatically make secrets available in the `tasks`. To make them available, use the `env` section in `.gitpod.yml`:

```yaml
env:
  NEXT_PUBLIC_ETHTCA: ${NEXT_PUBLIC_ETHTCA}
  NEXT_PRIVATE_KEY: ${NEXT_PRIVATE_KEY}
