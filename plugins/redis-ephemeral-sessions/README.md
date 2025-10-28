# Redis Ephemeral Sessions Plugin for SnappyMail

**Secure, ephemeral session storage using Redis with client-side encryption**

## 🎯 Overview

This plugin provides enterprise-grade security for SnappyMail by:

- **Client-side encryption** of credentials using WebCrypto (AES-GCM 256-bit)
- **Redis-backed storage** with automatic TTL expiry
- **Zero plaintext persistence** - credentials never touch disk in plain form
- **Ephemeral secrets** stored only in browser sessionStorage
- **HMAC-protected Redis keys** to prevent enumeration attacks

Perfect for privacy-focused deployments like [Forward Email](https://forwardemail.net) where zero-trust architecture is critical.

---

## 🔐 Security Architecture

### Encryption Flow

```
User Login
    ↓
Browser generates ephemeral secret S (crypto.randomUUID())
    ↓
WebCrypto encrypts {alias, password} with AES-GCM using PBKDF2-derived key
    ↓
Encrypted blob {ciphertext, iv, salt} sent to SnappyMail plugin
    ↓
Plugin stores blob in Redis with HMAC(alias, key_mask_secret) as key
    ↓
Redis expires key automatically after TTL (default: 4 hours)
```

### Decryption Flow

```
User needs IMAP connection
    ↓
Frontend requests encrypted blob from Redis via plugin
    ↓
Browser decrypts using ephemeral secret S from sessionStorage
    ↓
Credentials used for IMAP connection (never stored)
    ↓
Secret S cleared on tab close or logout
```

### Key Security Features

| Feature | Implementation | Benefit |
|---------|---------------|---------|
| **Client-side encryption** | AES-GCM (256-bit) via WebCrypto | Server never sees plaintext passwords |
| **Ephemeral secrets** | Stored only in sessionStorage | Secrets cleared on tab close |
| **Key derivation** | PBKDF2 (100k iterations, SHA-256) | Resistant to brute force |
| **Redis key masking** | HMAC-SHA256(alias, secret) | Prevents Redis key enumeration |
| **Automatic expiry** | Redis TTL (configurable) | No manual cleanup needed |
| **No disk persistence** | Memory-only storage | Eliminates disk attack vectors |

---

## 📦 Installation

### 1. Prerequisites

- **SnappyMail** 2.36.0 or higher
- **Redis** 5.0 or higher
- **PHP** 7.4 or higher with JSON extension
- **Predis library** (PHP Redis client)

### 2. Install Predis

```bash
# Via Composer in SnappyMail root directory
composer require predis/predis
```

### 3. Deploy Plugin

```bash
# Copy plugin to SnappyMail plugins directory
cp -r redis-ephemeral-sessions /path/to/snappymail/plugins/

# Ensure proper permissions
chmod -R 755 /path/to/snappymail/plugins/redis-ephemeral-sessions
```

### 4. Generate Key Mask Secret

```bash
# Option 1: Use provided generator
cd /path/to/snappymail/plugins/redis-ephemeral-sessions
php generate-secret.php

# Option 2: Use OpenSSL directly
openssl rand -base64 32
```

Save the generated secret securely - you'll need it for configuration.

### 5. Configure Plugin

1. Log into SnappyMail **admin panel**
2. Navigate to **Plugins**
3. Find **Redis Ephemeral Sessions** and click **Configure**
4. Enter configuration values:

| Setting | Description | Example |
|---------|-------------|---------|
| **Redis Host** | Redis server hostname/IP | `127.0.0.1` or `redis.example.com` |
| **Redis Port** | Redis server port | `6379` |
| **Use TLS** | Enable TLS/SSL encryption | `false` (or `true` for production) |
| **Redis Password** | AUTH password (if enabled) | `your-redis-password` |
| **Session TTL (seconds)** | Session expiration time | `14400` (4 hours) |
| **Key Mask Secret** | Base64 secret from step 4 | `abc123...xyz789==` |

5. Click **Save** and **Enable** the plugin

---

## 🚀 Usage

### Automatic Integration

The plugin automatically integrates with SnappyMail's authentication flow. No code changes required!

### Manual API Usage (Advanced)

If you need to programmatically manage sessions:

```javascript
// Store encrypted session
await window.RedisEphemeralSession.storeSession(
  'user@example.com',
  'password123',
  { customMeta: 'optional metadata' }
);

// Retrieve and decrypt session
const credentials = await window.RedisEphemeralSession.retrieveSession('user@example.com');
console.log(credentials.alias, credentials.password);

// Delete session (logout)
await window.RedisEphemeralSession.deleteSession('user@example.com');

// Refresh session TTL (extend expiry)
await window.RedisEphemeralSession.refreshSession('user@example.com');

// Get session status
const status = await window.RedisEphemeralSession.getSessionStatus('user@example.com');
console.log('TTL remaining:', status.ttl_remaining);
```

---

## 🔧 Configuration Reference

### Redis Settings

#### Production Configuration (TLS Enabled)

```ini
[redis]
host = "redis.production.example.com"
port = 6380
use_tls = true
password = "strong-redis-password"
ttl_seconds = 3600  ; 1 hour for high-security environments
```

#### Development Configuration (Local)

```ini
[redis]
host = "127.0.0.1"
port = 6379
use_tls = false
password = ""
ttl_seconds = 14400  ; 4 hours for convenience
```

#### High-Availability Configuration (Redis Sentinel)

For Redis Sentinel support, modify `RedisHelper.php` connection parameters:

```php
$params = [
    'tcp://sentinel1:26379',
    'tcp://sentinel2:26379',
    'tcp://sentinel3:26379'
];
$options = ['replication' => 'sentinel', 'service' => 'mymaster'];
self::$client = new \Predis\Client($params, $options);
```

### Security Settings

#### key_mask_secret

- **Purpose**: HMAC secret for Redis key generation
- **Format**: Base64-encoded 32 bytes
- **Generation**: `openssl rand -base64 32`
- **Security**: Store encrypted in SnappyMail config (automatically handled)

**Important**: Changing this secret invalidates ALL existing sessions!

---

## 🛡️ Security Best Practices

### Deployment Checklist

- [ ] **Use HTTPS** for all SnappyMail traffic (enforces secure context for WebCrypto)
- [ ] **Enable Redis AUTH** and use a strong password
- [ ] **Enable Redis TLS** for production environments
- [ ] **Firewall Redis** to allow only SnappyMail server access
- [ ] **Rotate key_mask_secret** periodically (e.g., every 90 days)
- [ ] **Monitor Redis** for suspicious access patterns
- [ ] **Backup Redis data** if persistence is enabled (though sessions are ephemeral)
- [ ] **Set appropriate TTL** based on your security requirements
- [ ] **Use Redis ACLs** (Redis 6+) to restrict plugin access
- [ ] **Enable logging** for audit trails

### Redis Hardening

```bash
# Redis configuration (redis.conf)

# Bind to specific interface
bind 127.0.0.1 ::1

# Enable authentication
requirepass your-strong-redis-password

# Disable dangerous commands
rename-command FLUSHDB ""
rename-command FLUSHALL ""
rename-command CONFIG ""

# Enable TLS (Redis 6+)
tls-port 6380
tls-cert-file /path/to/redis.crt
tls-key-file /path/to/redis.key
tls-ca-cert-file /path/to/ca.crt

# Set maxmemory policy (LRU eviction)
maxmemory 256mb
maxmemory-policy allkeys-lru
```

### Network Security

```bash
# Firewall rules (iptables example)

# Allow only SnappyMail server to access Redis
iptables -A INPUT -p tcp -s <snappymail-server-ip> --dport 6379 -j ACCEPT
iptables -A INPUT -p tcp --dport 6379 -j DROP

# Or use SSH tunnel for remote Redis
ssh -L 6379:localhost:6379 redis-server -N -f
```

---

## 🧪 Testing

### Test Redis Connection

```bash
# From SnappyMail server
redis-cli -h 127.0.0.1 -p 6379 -a your-password PING
# Expected: PONG
```

### Test Plugin API

```javascript
// Open browser console on SnappyMail login page

// Test connection
fetch('?/Json/&q[]=/0/', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ Action: 'RedisTestConnection' })
})
.then(r => r.json())
.then(d => console.log(d));

// Expected: { Result: { success: true, message: "Redis connection successful" } }
```

### Test Session Flow

```javascript
// Store test session
await window.RedisEphemeralSession.storeSession(
  'test@example.com',
  'test-password',
  { test: true }
);

// Verify stored
const status = await window.RedisEphemeralSession.getSessionStatus('test@example.com');
console.log('Exists:', status.exists, 'TTL:', status.ttl_remaining);

// Retrieve and verify
const creds = await window.RedisEphemeralSession.retrieveSession('test@example.com');
console.log('Decrypted:', creds);

// Cleanup
await window.RedisEphemeralSession.deleteSession('test@example.com');
```

### Verify Redis Keys

```bash
# List session keys
redis-cli -a your-password KEYS "snappymail:v1:session:*"

# Check specific session TTL
redis-cli -a your-password TTL "snappymail:v1:session:abc123..."

# Verify key content (should be encrypted JSON blob)
redis-cli -a your-password GET "snappymail:v1:session:abc123..."
```

---

## 📊 Monitoring

### Redis Metrics

```bash
# Monitor Redis in real-time
redis-cli -a your-password --stat

# Get memory usage
redis-cli -a your-password INFO memory

# Get session key count
redis-cli -a your-password --scan --pattern "snappymail:v1:session:*" | wc -l

# Monitor active connections
redis-cli -a your-password CLIENT LIST
```

### SnappyMail Logs

```bash
# Check plugin logs
tail -f /path/to/snappymail/data/logs/log-*.txt | grep "REDIS-SESSION"

# Expected entries:
# [INFO] Redis Ephemeral Session: Login success for user@example.com
# [ERROR] Redis Session Create Error: Connection failed
```

---

## 🐛 Troubleshooting

### Common Issues

#### Issue: "Predis library not found"

```bash
# Install Predis via Composer
cd /path/to/snappymail
composer require predis/predis

# Or download manually
wget https://github.com/predis/predis/archive/refs/tags/v2.2.2.tar.gz
tar -xzf v2.2.2.tar.gz -C vendor/
```

#### Issue: "Redis connection failed"

```bash
# Check Redis is running
systemctl status redis

# Test connection
redis-cli -h 127.0.0.1 -p 6379 ping

# Check firewall
netstat -tuln | grep 6379

# Verify credentials
redis-cli -h host -p port -a password PING
```

#### Issue: "key_mask_secret not configured"

Generate secret and add to plugin configuration:

```bash
openssl rand -base64 32
```

Then add to SnappyMail admin panel under plugin settings.

#### Issue: "Session not found or expired"

- Check Redis TTL: `redis-cli TTL "snappymail:v1:session:*"`
- Verify ephemeral secret in browser: `console.log(sessionStorage.getItem('snappymail_ephemeral_secret'))`
- Ensure session was created: Check Redis keys with `KEYS "snappymail:v1:session:*"`

#### Issue: "WebCrypto not available"

- **Cause**: SnappyMail not served over HTTPS
- **Solution**: Enable HTTPS (WebCrypto requires secure context)

```nginx
# Nginx HTTPS configuration
server {
    listen 443 ssl http2;
    server_name mail.example.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://localhost:8080;
    }
}
```

---

## 🔄 Migration & Upgrades

### Upgrading from Standard Sessions

1. **Backup existing SnappyMail data**
2. **Install and configure plugin**
3. **Enable plugin** (existing sessions remain functional)
4. **Users re-login** to migrate to Redis sessions
5. **Old sessions expire** naturally via SnappyMail's built-in mechanism

No data loss occurs - the plugin adds an additional storage layer.

### Rotating key_mask_secret

**Warning**: This invalidates ALL active sessions!

```bash
# Generate new secret
NEW_SECRET=$(openssl rand -base64 32)

# Update plugin configuration in SnappyMail admin panel
# Users will need to re-login

# Cleanup old Redis keys (optional)
redis-cli --scan --pattern "snappymail:v1:session:*" | xargs redis-cli DEL
```

---

## 📈 Performance Considerations

### Redis Sizing

Estimate memory usage:

```
Average session blob size: ~500 bytes (encrypted)
Concurrent users: 1000
Total memory: 1000 × 500 bytes = ~500 KB

Add 20% overhead: 600 KB
```

For 10,000 concurrent users: ~6 MB

### Optimization Tips

1. **Tune TTL** based on usage patterns (shorter = less memory)
2. **Enable Redis persistence** (AOF/RDB) if session durability is critical
3. **Use Redis maxmemory-policy** to evict old keys: `allkeys-lru`
4. **Monitor key count** and adjust `maxmemory` accordingly
5. **Use Redis Cluster** for horizontal scaling (>100k users)

---

## 🛠️ Development

### File Structure

```
redis-ephemeral-sessions/
├── index.php              # Main plugin class (hooks, JSON APIs)
├── RedisHelper.php        # Redis connection and storage logic
├── assets/
│   └── session.js         # Client-side encryption/decryption
├── generate-secret.php    # CLI tool for secret generation
└── README.md              # This file
```

### Extending the Plugin

#### Add Custom Hooks

```php
// In index.php
$this->addHook('filter.login-credentials', 'OnFilterCredentials');

public function OnFilterCredentials(string &$sEmail, string &$sPassword) : void
{
    // Custom logic before login
}
```

#### Add Custom Metadata

```javascript
// In client code
await window.RedisEphemeralSession.storeSession(
  'user@example.com',
  'password',
  {
    ipAddress: '192.168.1.1',
    deviceId: 'unique-device-id',
    mfa_verified: true
  }
);
```

#### Modify Encryption Parameters

```javascript
// In assets/session.js
const PBKDF2_ITERATIONS = 200000; // Increase for more security (slower)
```

---

## 🤝 Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

MIT License - see LICENSE file for details

---

## 🙏 Credits

Developed by [Forward Email](https://forwardemail.net) for privacy-focused email infrastructure.

Built with:
- [SnappyMail](https://snappymail.eu) - Modern webmail client
- [Predis](https://github.com/predis/predis) - PHP Redis client
- [WebCrypto API](https://www.w3.org/TR/WebCryptoAPI/) - Browser cryptography

---

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/forwardemail/snappymail-redis-sessions/issues)
- **Email**: support@forwardemail.net
- **Documentation**: [Forward Email Docs](https://forwardemail.net/docs)

---

## 🔮 Roadmap

- [ ] Redis Cluster support
- [ ] Redis Sentinel support
- [ ] Session sharing across multiple SnappyMail instances
- [ ] WebAuthn integration for hardware-backed keys
- [ ] KMS envelope encryption for Redis blobs
- [ ] Session analytics dashboard
- [ ] Automatic key rotation
- [ ] TOTP-based session re-authentication

---

**Made with ❤️ for privacy-conscious email users**
