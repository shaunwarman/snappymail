# Quick Start Guide - Redis Ephemeral Sessions

## ⚡ 5-Minute Setup

### 1. Prerequisites Check (1 minute)

```bash
# Check PHP version (need 7.4+)
php -v

# Check Redis is running
redis-cli ping
# Expected: PONG

# Check Composer is available
composer --version
```

### 2. Install Dependencies (2 minutes)

```bash
# Navigate to SnappyMail root
cd /path/to/snappymail

# Install Predis
composer require predis/predis

# OR download manually
wget https://github.com/predis/predis/archive/refs/tags/v2.2.2.tar.gz
tar -xzf v2.2.2.tar.gz -C vendor/
```

### 3. Generate Secret (30 seconds)

```bash
# Option 1: Use plugin utility
cd plugins/redis-ephemeral-sessions
php generate-secret.php

# Option 2: Use OpenSSL
openssl rand -base64 32

# Save the output - you'll need it!
```

### 4. Configure Plugin (1 minute)

1. Open SnappyMail admin: `https://your-domain.com/?admin`
2. Go to: **Plugins** → **Redis Ephemeral Sessions** → **Configure**
3. Enter settings:
   - **Redis Host**: `127.0.0.1`
   - **Redis Port**: `6379`
   - **Session TTL**: `14400` (4 hours)
   - **Key Mask Secret**: *paste secret from step 3*
4. Click **Save**
5. Check **Enable Plugin**

### 5. Test (30 seconds)

```bash
# Test connection
curl -X POST 'https://your-domain.com/?/Json/&q[]=/0/' \
  -H 'Content-Type: application/json' \
  -d '{"Action":"RedisTestConnection"}'

# Expected: {"Result":{"success":true,"message":"Redis connection successful"}}
```

---

## 🎯 Common Commands

### Generate New Secret
```bash
openssl rand -base64 32
```

### Check Redis Connection
```bash
redis-cli -h 127.0.0.1 -p 6379 ping
```

### View Active Sessions
```bash
redis-cli KEYS "snappymail:v1:session:*"
```

### Count Active Sessions
```bash
redis-cli --scan --pattern "snappymail:v1:session:*" | wc -l
```

### Check Session TTL
```bash
redis-cli TTL "snappymail:v1:session:<key>"
```

### Clear All Sessions (BE CAREFUL!)
```bash
redis-cli --scan --pattern "snappymail:v1:session:*" | xargs redis-cli DEL
```

---

## 🧪 Testing in Browser Console

### Test Session Storage
```javascript
// Store test session
await window.RedisEphemeralSession.storeSession(
  'test@example.com',
  'test-password',
  { test: true }
);
// Expected: { success: true, ttl: 14400 }
```

### Check Session Status
```javascript
const status = await window.RedisEphemeralSession.getSessionStatus('test@example.com');
console.log(status);
// Expected: { success: true, exists: true, ttl_remaining: 14400 }
```

### Retrieve Session
```javascript
const credentials = await window.RedisEphemeralSession.retrieveSession('test@example.com');
console.log(credentials);
// Expected: { alias: "test@example.com", password: "test-password", meta: {...} }
```

### Delete Session
```javascript
await window.RedisEphemeralSession.deleteSession('test@example.com');
// Expected: true
```

---

## 🔧 Troubleshooting

### Problem: "Predis library not found"
```bash
composer require predis/predis
```

### Problem: "Redis connection failed"
```bash
# Check Redis is running
systemctl status redis
# or
ps aux | grep redis

# Start Redis if needed
systemctl start redis
# or
redis-server
```

### Problem: "key_mask_secret not configured"
```bash
# Generate new secret
openssl rand -base64 32

# Add to plugin config in admin panel
```

### Problem: "WebCrypto not available"
**Solution**: Enable HTTPS (WebCrypto requires secure context)

---

## 📋 Configuration Reference

### Development (Local)
```ini
host = 127.0.0.1
port = 6379
use_tls = false
password = (empty)
ttl_seconds = 14400  # 4 hours
key_mask_secret = <generated-secret>
```

### Production (Secure)
```ini
host = redis.prod.example.com
port = 6380
use_tls = true
password = <strong-password>
ttl_seconds = 3600   # 1 hour
key_mask_secret = <generated-secret>
```

---

## 🚀 Next Steps

- **Full Documentation**: See [README.md](./README.md)
- **Integration Examples**: See [INTEGRATION.md](./INTEGRATION.md)
- **Security Guide**: See README.md § Security Best Practices
- **Support**: support@forwardemail.net

---

## 📊 What You Get

✅ **Client-side encryption** (AES-GCM 256-bit)
✅ **Zero disk persistence** (memory-only)
✅ **Automatic expiry** (Redis TTL)
✅ **HMAC-protected keys** (anti-enumeration)
✅ **Production-ready** (TLS, AUTH, logging)

---

**Ready to use!** 🎉

For detailed documentation, troubleshooting, and advanced usage, see the full [README.md](./README.md).
