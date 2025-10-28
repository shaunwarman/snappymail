# Integration Guide

This guide shows how to integrate Redis Ephemeral Sessions with custom SnappyMail workflows.

## Quick Start

### Basic Session Storage

```javascript
// On login form submission
document.getElementById('login-form').addEventListener('submit', async (e) => {
  e.preventDefault();

  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;

  try {
    // Store encrypted session in Redis
    const result = await window.RedisEphemeralSession.storeSession(
      email,
      password,
      {
        loginTime: new Date().toISOString(),
        userAgent: navigator.userAgent
      }
    );

    console.log('Session stored:', result);

    // Continue with SnappyMail login flow
    // The credentials are now securely stored and can be retrieved later

  } catch (error) {
    console.error('Failed to store session:', error);
    alert('Session storage failed. Please try again.');
  }
});
```

### Session Retrieval

```javascript
// When you need to retrieve credentials
async function getCredentials(email) {
  try {
    const credentials = await window.RedisEphemeralSession.retrieveSession(email);

    return {
      username: credentials.alias,
      password: credentials.password,
      metadata: credentials.meta
    };
  } catch (error) {
    console.error('Failed to retrieve credentials:', error);
    return null;
  }
}
```

### Session Cleanup

```javascript
// On logout
document.getElementById('logout-button').addEventListener('click', async () => {
  const email = getCurrentUserEmail(); // Your function to get current user

  try {
    // Delete from Redis
    await window.RedisEphemeralSession.deleteSession(email);

    // Clear ephemeral secret
    window.RedisEphemeralSession.clearSecret();

    console.log('Session cleared');

    // Continue with SnappyMail logout
  } catch (error) {
    console.error('Logout error:', error);
  }
});
```

## Advanced Usage

### Session Health Monitoring

```javascript
// Check session status periodically
async function monitorSession(email) {
  setInterval(async () => {
    const status = await window.RedisEphemeralSession.getSessionStatus(email);

    if (!status.exists) {
      console.warn('Session expired, redirecting to login...');
      window.location.href = '/login';
      return;
    }

    // Warn user if session expires soon (< 5 minutes)
    if (status.ttl_remaining < 300) {
      showWarning(`Session expires in ${Math.floor(status.ttl_remaining / 60)} minutes`);

      // Offer to extend session
      if (confirm('Extend session?')) {
        await window.RedisEphemeralSession.refreshSession(email);
      }
    }
  }, 60000); // Check every minute
}
```

### Automatic Session Refresh

```javascript
// Keep session alive with user activity
let activityTimeout;

function setupAutoRefresh(email) {
  const refreshSession = async () => {
    try {
      await window.RedisEphemeralSession.refreshSession(email);
      console.log('Session refreshed');
    } catch (error) {
      console.error('Refresh failed:', error);
    }
  };

  // Refresh on any user activity
  ['mousedown', 'keypress', 'scroll', 'touchstart'].forEach(event => {
    document.addEventListener(event, () => {
      clearTimeout(activityTimeout);
      activityTimeout = setTimeout(refreshSession, 300000); // 5 minutes
    });
  });
}
```

### Multi-Account Support

```javascript
// Store multiple accounts
async function storeMultipleAccounts(accounts) {
  const results = await Promise.allSettled(
    accounts.map(({ email, password }) =>
      window.RedisEphemeralSession.storeSession(email, password)
    )
  );

  results.forEach((result, index) => {
    if (result.status === 'fulfilled') {
      console.log(`Account ${accounts[index].email}: Stored`);
    } else {
      console.error(`Account ${accounts[index].email}: Failed`, result.reason);
    }
  });
}

// Switch between accounts
async function switchAccount(fromEmail, toEmail) {
  try {
    // Retrieve new account credentials
    const credentials = await window.RedisEphemeralSession.retrieveSession(toEmail);

    if (!credentials) {
      throw new Error('Account not found');
    }

    // Perform account switch in SnappyMail
    // (Implementation depends on your SnappyMail setup)

    console.log(`Switched from ${fromEmail} to ${toEmail}`);
  } catch (error) {
    console.error('Account switch failed:', error);
  }
}
```

### Custom Encryption Metadata

```javascript
// Store additional encrypted metadata
async function storeWithMetadata(email, password) {
  const metadata = {
    deviceId: getDeviceId(),
    ipAddress: await fetch('https://api.ipify.org?format=json')
      .then(r => r.json())
      .then(d => d.ip),
    loginTime: Date.now(),
    userAgent: navigator.userAgent,
    screenResolution: `${screen.width}x${screen.height}`,
    timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
    // Custom application data
    customField1: 'value1',
    customField2: 'value2'
  };

  await window.RedisEphemeralSession.storeSession(email, password, metadata);
}

// Retrieve and use metadata
async function getSessionMetadata(email) {
  const session = await window.RedisEphemeralSession.retrieveSession(email);
  return session.meta;
}
```

## React Integration

```jsx
import { useEffect, useState } from 'react';

function useRedisSession(email) {
  const [session, setSession] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let mounted = true;

    async function loadSession() {
      try {
        const credentials = await window.RedisEphemeralSession.retrieveSession(email);
        if (mounted) {
          setSession(credentials);
          setError(null);
        }
      } catch (err) {
        if (mounted) {
          setError(err.message);
          setSession(null);
        }
      } finally {
        if (mounted) {
          setLoading(false);
        }
      }
    }

    loadSession();

    return () => {
      mounted = false;
    };
  }, [email]);

  const refresh = async () => {
    await window.RedisEphemeralSession.refreshSession(email);
  };

  const destroy = async () => {
    await window.RedisEphemeralSession.deleteSession(email);
    setSession(null);
  };

  return { session, loading, error, refresh, destroy };
}

// Usage in component
function MailComponent({ email }) {
  const { session, loading, error, refresh, destroy } = useRedisSession(email);

  if (loading) return <div>Loading session...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div>
      <p>Logged in as: {session.alias}</p>
      <button onClick={refresh}>Extend Session</button>
      <button onClick={destroy}>Logout</button>
    </div>
  );
}
```

## Vue.js Integration

```vue
<template>
  <div>
    <div v-if="loading">Loading session...</div>
    <div v-else-if="error">Error: {{ error }}</div>
    <div v-else>
      <p>Logged in as: {{ session.alias }}</p>
      <button @click="refreshSession">Extend Session</button>
      <button @click="destroySession">Logout</button>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      session: null,
      loading: true,
      error: null
    };
  },

  async mounted() {
    await this.loadSession();
  },

  methods: {
    async loadSession() {
      try {
        this.session = await window.RedisEphemeralSession.retrieveSession(this.email);
        this.error = null;
      } catch (err) {
        this.error = err.message;
      } finally {
        this.loading = false;
      }
    },

    async refreshSession() {
      await window.RedisEphemeralSession.refreshSession(this.email);
    },

    async destroySession() {
      await window.RedisEphemeralSession.deleteSession(this.email);
      window.RedisEphemeralSession.clearSecret();
      this.$router.push('/login');
    }
  },

  props: ['email']
};
</script>
```

## Server-Side Integration (PHP)

```php
<?php

// Custom endpoint to check session validity
function checkUserSession($email) {
    // Initialize Redis helper
    \RedisEphemeralSessions\RedisHelper::setConfig([
        'host' => '127.0.0.1',
        'port' => 6379,
        'use_tls' => false,
        'password' => '',
        'ttl_seconds' => 14400,
        'key_mask_secret' => 'your-base64-secret-here'
    ]);

    // Check if session exists
    $ttl = \RedisEphemeralSessions\RedisHelper::getSessionTTL($email);

    if ($ttl === null) {
        return [
            'valid' => false,
            'message' => 'Session not found or expired'
        ];
    }

    return [
        'valid' => true,
        'ttl_remaining' => $ttl
    ];
}

// Cleanup expired sessions (cron job)
function cleanupExpiredSessions() {
    // Redis automatically expires keys with TTL
    // But you can manually clean up if needed

    $redis = new \Predis\Client([
        'host' => '127.0.0.1',
        'port' => 6379
    ]);

    $keys = $redis->keys('snappymail:v1:session:*');

    foreach ($keys as $key) {
        $ttl = $redis->ttl($key);

        // Force delete if TTL is less than 60 seconds
        if ($ttl > 0 && $ttl < 60) {
            $redis->del($key);
            error_log("Cleaned up session key: $key");
        }
    }
}
```

## WebSocket Integration

```javascript
// Real-time session synchronization across tabs
class SessionSync {
  constructor(email) {
    this.email = email;
    this.channel = new BroadcastChannel('redis-session-sync');
    this.setupListeners();
  }

  setupListeners() {
    this.channel.addEventListener('message', (event) => {
      const { type, email } = event.data;

      if (email !== this.email) return;

      switch (type) {
        case 'logout':
          console.log('Logout detected in another tab');
          window.location.href = '/login';
          break;

        case 'refresh':
          console.log('Session refreshed in another tab');
          break;

        case 'update':
          console.log('Session updated in another tab');
          this.reloadSession();
          break;
      }
    });
  }

  async logout() {
    await window.RedisEphemeralSession.deleteSession(this.email);
    this.channel.postMessage({ type: 'logout', email: this.email });
  }

  async refresh() {
    await window.RedisEphemeralSession.refreshSession(this.email);
    this.channel.postMessage({ type: 'refresh', email: this.email });
  }

  async reloadSession() {
    const session = await window.RedisEphemeralSession.retrieveSession(this.email);
    // Update UI with fresh session data
  }
}
```

## Testing Utilities

```javascript
// Session testing helper
class SessionTester {
  static async testEncryption() {
    const testData = {
      alias: 'test@example.com',
      password: 'test-password-123',
      meta: { test: true }
    };

    const secret = crypto.randomUUID();
    const redisSes = window.RedisEphemeralSession;

    // Test encryption
    const encrypted = await redisSes.encryptPayload(secret, testData);
    console.log('Encrypted:', encrypted);

    // Test decryption
    const decrypted = await redisSes.decryptPayload(
      secret,
      encrypted.ciphertext,
      encrypted.iv,
      encrypted.salt
    );
    console.log('Decrypted:', decrypted);

    // Verify
    const match = JSON.stringify(testData) === JSON.stringify(decrypted);
    console.log('Encryption/Decryption:', match ? 'PASS' : 'FAIL');

    return match;
  }

  static async testFullFlow(email, password) {
    console.group('Testing Full Session Flow');

    try {
      // Store
      console.log('1. Storing session...');
      await window.RedisEphemeralSession.storeSession(email, password);
      console.log('✓ Stored');

      // Status
      console.log('2. Checking status...');
      const status = await window.RedisEphemeralSession.getSessionStatus(email);
      console.log('✓ Status:', status);

      // Retrieve
      console.log('3. Retrieving session...');
      const creds = await window.RedisEphemeralSession.retrieveSession(email);
      console.log('✓ Retrieved:', creds);

      // Refresh
      console.log('4. Refreshing session...');
      await window.RedisEphemeralSession.refreshSession(email);
      console.log('✓ Refreshed');

      // Delete
      console.log('5. Deleting session...');
      await window.RedisEphemeralSession.deleteSession(email);
      console.log('✓ Deleted');

      console.log('✓ All tests passed!');
      return true;
    } catch (error) {
      console.error('✗ Test failed:', error);
      return false;
    } finally {
      console.groupEnd();
    }
  }
}

// Run tests
// SessionTester.testEncryption();
// SessionTester.testFullFlow('test@example.com', 'test-password');
```

## Best Practices

### 1. Always Handle Errors

```javascript
try {
  await window.RedisEphemeralSession.storeSession(email, password);
} catch (error) {
  // Log error for debugging
  console.error('Session store error:', error);

  // Show user-friendly message
  showNotification('Failed to store session. Please try again.');

  // Optionally retry
  setTimeout(() => {
    window.RedisEphemeralSession.storeSession(email, password);
  }, 5000);
}
```

### 2. Validate Before Operations

```javascript
async function safeStoreSession(email, password) {
  // Validate inputs
  if (!email || !email.includes('@')) {
    throw new Error('Invalid email address');
  }

  if (!password || password.length < 8) {
    throw new Error('Password too short');
  }

  // Check if WebCrypto is available
  if (!window.crypto || !window.crypto.subtle) {
    throw new Error('WebCrypto not available. Please use HTTPS.');
  }

  // Proceed with storage
  return await window.RedisEphemeralSession.storeSession(email, password);
}
```

### 3. Implement Graceful Degradation

```javascript
async function robustSessionStore(email, password) {
  try {
    // Try Redis ephemeral session
    await window.RedisEphemeralSession.storeSession(email, password);
    console.log('Using Redis ephemeral session');
  } catch (error) {
    console.warn('Redis session failed, falling back:', error);

    // Fallback to standard SnappyMail session
    // (Your fallback logic here)
  }
}
```

---

## Support

For more examples and support:
- **Documentation**: See main [README.md](./README.md)
- **Issues**: [GitHub Issues](https://github.com/forwardemail/snappymail-redis-sessions/issues)
- **Email**: support@forwardemail.net
