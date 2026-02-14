# DocVerse-AI API Security Guide

## Table of Contents
1. [Security Overview](#security-overview)
2. [Authentication Mechanisms](#authentication-mechanisms)
3. [Authorization and Access Control](#authorization-and-access-control)
4. [API Key Management](#api-key-management)
5. [Rate Limiting and DDoS Protection](#rate-limiting-and-ddos-protection)
6. [Input Validation and Sanitization](#input-validation-and-sanitization)
7. [Data Encryption](#data-encryption)
8. [Secure Communication](#secure-communication)
9. [Audit Logging and Monitoring](#audit-logging-and-monitoring)
10. [Security Best Practices](#security-best-practices)

---

## Security Overview

The DocVerse-AI API security model is designed to provide enterprise-grade protection for all API interactions while maintaining usability and performance. The security framework implements defense-in-depth principles with multiple layers of protection.

### Security Layers

1. **Network Security**: TLS encryption, firewall rules, DDoS protection
2. **Authentication**: JWT tokens, API keys, OAuth 2.0
3. **Authorization**: Role-based access control (RBAC), permission-based access
4. **Input Validation**: Request validation, SQL injection prevention, XSS protection
5. **Data Protection**: Encryption at rest and in transit, data masking
6. **Monitoring**: Audit logging, anomaly detection, security alerts

### Security Principles

- **Zero Trust**: Never trust, always verify
- **Least Privilege**: Minimum necessary access
- **Defense in Depth**: Multiple security layers
- **Fail Securely**: Default to secure configurations
- **Transparency**: Clear security policies and procedures

---

## Authentication Mechanisms

### JWT-Based Authentication

#### Token Structure
```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT",
    "kid": "key-id-123"
  },
  "payload": {
    "sub": "user_123",
    "email": "user@example.com",
    "roles": ["user", "premium"],
    "permissions": ["search:read", "ai:generate"],
    "tenantId": "tenant_123",
    "iat": 1640995200,
    "exp": 1640998800,
    "iss": "docverse-api",
    "aud": "docverse-client",
    "jti": "token-id-456"
  }
}
```

#### Token Validation Process
```javascript
class JWTValidator {
  constructor(publicKey, options = {}) {
    this.publicKey = publicKey;
    this.issuer = options.issuer || 'docverse-api';
    this.audience = options.audience || 'docverse-client';
    this.clockTolerance = options.clockTolerance || 30; // seconds
  }
  
  async validate(token) {
    try {
      // Verify signature
      const decoded = jwt.verify(token, this.publicKey, {
        algorithms: ['RS256'],
        issuer: this.issuer,
        audience: this.audience,
        clockTolerance: this.clockTolerance
      });
      
      // Additional custom validations
      this.validateUserStatus(decoded);
      this.validateTenantAccess(decoded);
      
      return decoded;
    } catch (error) {
      throw new AuthenticationError(`Token validation failed: ${error.message}`);
    }
  }
  
  validateUserStatus(payload) {
    // Check if user is active and not locked
    // This would typically involve a database lookup
  }
  
  validateTenantAccess(payload) {
    // Validate tenant access and permissions
    // Check if tenant is active and in good standing
  }
}
```

### API Key Authentication

#### API Key Structure
```json
{
  "keyId": "key_123456789",
  "keyHash": "sha256_hash_of_actual_key",
  "name": "Production API Key",
  "permissions": ["search:read", "analytics:read"],
  "rateLimits": {
    "requestsPerMinute": 1000,
    "requestsPerHour": 10000
  },
  "ipWhitelist": ["192.168.1.0/24", "10.0.0.0/8"],
  "createdAt": "2024-01-01T00:00:00Z",
  "expiresAt": "2025-01-01T00:00:00Z",
  "isActive": true,
  "lastUsedAt": "2024-01-15T12:30:00Z"
}
```

#### API Key Validation
```javascript
class APIKeyValidator {
  constructor(apiKeyService) {
    this.apiKeyService = apiKeyService;
  }
  
  async validate(request) {
    const apiKey = this.extractAPIKey(request);
    if (!apiKey) {
      throw new AuthenticationError('API key required');
    }
    
    const keyData = await this.apiKeyService.getKeyData(apiKey);
    if (!keyData || !keyData.isActive) {
      throw new AuthenticationError('Invalid or inactive API key');
    }
    
    // Validate expiration
    if (keyData.expiresAt && new Date() > new Date(keyData.expiresAt)) {
      throw new AuthenticationError('API key expired');
    }
    
    // Validate IP whitelist
    if (keyData.ipWhitelist && keyData.ipWhitelist.length > 0) {
      const clientIP = this.getClientIP(request);
      if (!this.isIPWhitelisted(clientIP, keyData.ipWhitelist)) {
        throw new AuthenticationError('IP address not whitelisted');
      }
    }
    
    // Update last used timestamp
    await this.apiKeyService.updateLastUsed(keyData.keyId);
    
    return keyData;
  }
  
  extractAPIKey(request) {
    // Try Authorization header first
    const authHeader = request.headers['authorization'];
    if (authHeader && authHeader.startsWith('Bearer ')) {
      return authHeader.substring(7);
    }
    
    // Try query parameter
    if (request.query.api_key) {
      return request.query.api_key;
    }
    
    // Try custom header
    if (request.headers['x-api-key']) {
      return request.headers['x-api-key'];
    }
    
    return null;
  }
  
  isIPWhitelisted(clientIP, whitelist) {
    for (const allowedIP of whitelist) {
      if (this.ipInCIDR(clientIP, allowedIP)) {
        return true;
      }
    }
    return false;
  }
  
  ipInCIDR(ip, cidr) {
    const [network, prefixLength] = cidr.split('/');
    const ipInt = this.ipToInt(ip);
    const networkInt = this.ipToInt(network);
    const mask = (0xffffffff << (32 - parseInt(prefixLength))) >>> 0;
    
    return (ipInt & mask) === (networkInt & mask);
  }
  
  ipToInt(ip) {
    return ip.split('.').reduce((acc, octet) => (acc << 8) + parseInt(octet), 0) >>> 0;
  }
}
```

---

## Authorization and Access Control

### Role-Based Access Control (RBAC)

#### Role Definitions
```yaml
roles:
  user:
    name: "User"
    permissions:
      - "search:read"
      - "content:read"
      - "profile:read"
      - "profile:update"
    
  premium:
    name: "Premium User"
    inherits: "user"
    permissions:
      - "ai:generate"
      - "analytics:read"
      - "collaboration:create"
    
  admin:
    name: "Administrator"
    permissions:
      - "admin:*"
    
  api_client:
    name: "API Client"
    permissions:
      - "search:read"
      - "analytics:read"
      - "webhook:manage"
```

#### Permission Evaluation
```javascript
class PermissionEvaluator {
  constructor(userService) {
    this.userService = userService;
  }
  
  async hasPermission(userId, resource, action, context = {}) {
    const user = await this.userService.getUserWithRoles(userId);
    
    // Check explicit permissions
    for (const role of user.roles) {
      for (const permission of role.permissions) {
        if (this.matchesPermission(permission, resource, action)) {
          return true;
        }
      }
    }
    
    // Check inherited permissions
    for (const role of user.roles) {
      if (role.inherits) {
        const parentRole = await this.userService.getRole(role.inherits);
        if (parentRole) {
          for (const permission of parentRole.permissions) {
            if (this.matchesPermission(permission, resource, action)) {
              return true;
            }
          }
        }
      }
    }
    
    // Check contextual permissions
    return this.checkContextualPermissions(user, resource, action, context);
  }
  
  matchesPermission(permission, resource, action) {
    if (permission === '*') return true;
    if (permission === `${resource}:*`) return true;
    if (permission === `${resource}:${action}`) return true;
    return false;
  }
  
  async checkContextualPermissions(user, resource, action, context) {
    switch (resource) {
      case 'content':
        return this.checkContentPermissions(user, action, context);
      case 'analytics':
        return this.checkAnalyticsPermissions(user, action, context);
      default:
        return false;
    }
  }
  
  async checkContentPermissions(user, action, context) {
    // Users can only edit their own content
    if (action === 'update' || action === 'delete') {
      const content = await this.contentService.getContent(context.contentId);
      return content.createdBy === user.id;
    }
    return false;
  }
  
  async checkAnalyticsPermissions(user, action, context) {
    // Users can only access their own analytics data
    if (context.tenantId && user.tenantId !== context.tenantId) {
      return false;
    }
    return true;
  }
}
```

### Resource-Based Access Control

#### Resource Ownership Model
```javascript
class ResourceAccessController {
  async checkResourceAccess(userId, resourceId, action) {
    const resource = await this.getResource(resourceId);
    const user = await this.getUser(userId);
    
    // Check ownership
    if (this.isOwner(resource, user)) {
      return true;
    }
    
    // Check shared access
    if (await this.hasSharedAccess(resource, user, action)) {
      return true;
    }
    
    // Check public access
    if (resource.isPublic && this.isReadAction(action)) {
      return true;
    }
    
    return false;
  }
  
  isOwner(resource, user) {
    return resource.createdBy === user.id || 
           (resource.tenantId && resource.tenantId === user.tenantId);
  }
  
  async hasSharedAccess(resource, user, action) {
    const sharedAccess = await this.getSharedAccess(resource.id, user.id);
    return sharedAccess && sharedAccess.permissions.includes(action);
  }
  
  isReadAction(action) {
    return ['read', 'list', 'search'].includes(action);
  }
}
```

---

## API Key Management

### Key Generation and Storage

#### Secure Key Generation
```javascript
class APIKeyManager {
  constructor(encryptionService) {
    this.encryptionService = encryptionService;
  }
  
  async generateAPIKey(options = {}) {
    const keyId = this.generateKeyId();
    const rawKey = this.generateRawKey();
    const keyHash = await this.hashKey(rawKey);
    
    const encryptedKey = await this.encryptionService.encrypt(rawKey);
    
    const keyData = {
      keyId,
      keyHash,
      encryptedKey,
      name: options.name || 'API Key',
      permissions: options.permissions || [],
      rateLimits: options.rateLimits || this.getDefaultRateLimits(),
      ipWhitelist: options.ipWhitelist || [],
      createdAt: new Date(),
      expiresAt: options.expiresAt || null,
      isActive: true
    };
    
    await this.storeKeyData(keyData);
    
    // Return only the raw key (never store it)
    return {
      keyId,
      apiKey: rawKey,
      name: keyData.name
    };
  }
  
  generateKeyId() {
    return 'key_' + crypto.randomBytes(16).toString('hex');
  }
  
  generateRawKey() {
    const prefix = 'dvsk_'; // DocVerse API Key prefix
    const randomPart = crypto.randomBytes(32).toString('base64url');
    return prefix + randomPart;
  }
  
  async hashKey(key) {
    return crypto.createHash('sha256').update(key).digest('hex');
  }
  
  async storeKeyData(keyData) {
    // Store in secure database with encryption at rest
    await this.db.collection('api_keys').insertOne(keyData);
  }
  
  async rotateKey(keyId) {
    const existingKey = await this.getKeyData(keyId);
    if (!existingKey) {
      throw new Error('API key not found');
    }
    
    // Deactivate old key
    await this.deactivateKey(keyId);
    
    // Generate new key with same permissions
    return this.generateAPIKey({
      name: existingKey.name,
      permissions: existingKey.permissions,
      rateLimits: existingKey.rateLimits,
      ipWhitelist: existingKey.ipWhitelist,
      expiresAt: existingKey.expiresAt
    });
  }
}
```

### Key Rotation and Revocation

#### Automated Key Rotation
```javascript
class KeyRotationService {
  constructor(apiKeyManager, notificationService) {
    this.apiKeyManager = apiKeyManagerManager;
    this.notificationService = notificationService;
  }
  
  async scheduleRotation(keyId, rotationInterval) {
    const key = await this.apiKeyManager.getKeyData(keyId);
    if (!key) {
      throw new Error('API key not found');
    }
    
    const rotationDate = new Date();
    rotationDate.setDate(rotationDate.getDate() + rotationInterval);
    
    await this.scheduleJob({
      type: 'key_rotation',
      keyId,
      scheduledFor: rotationDate
    });
  }
  
  async performRotation(keyId) {
    try {
      const newKey = await this.apiKeyManager.rotateKey(keyId);
      
      // Notify key owner
      await this.notificationService.sendKeyRotationNotification({
        keyId,
        newKeyId: newKey.keyId,
        rotationDate: new Date()
      });
      
      return newKey;
    } catch (error) {
      // Log error and notify administrators
      await this.notificationService.sendRotationFailureNotification({
        keyId,
        error: error.message
      });
      
      throw error;
    }
  }
  
  async revokeKey(keyId, reason) {
    const key = await this.apiKeyManager.getKeyData(keyId);
    if (!key) {
      throw new Error('API key not found');
    }
    
    // Immediately deactivate key
    await this.apiKeyManager.deactivateKey(keyId);
    
    // Log revocation
    await this.logKeyRevocation({
      keyId,
      reason,
      timestamp: new Date()
    });
    
    // Notify key owner
    await this.notificationService.sendKeyRevocationNotification({
      keyId,
      reason
    });
  }
}
```

---

## Rate Limiting and DDoS Protection

### Multi-Tier Rate Limiting

#### Hierarchical Rate Limiting
```javascript
class RateLimitingService {
  constructor(redisClient) {
    this.redis = redisClient;
    this.limits = {
      global: {
        requestsPerSecond: 10000,
        burstCapacity: 20000
      },
      perUser: {
        free: { requestsPerMinute: 100, burstCapacity: 150 },
        premium: { requestsPerMinute: 1000, burstCapacity: 1500 },
        enterprise: { requestsPerMinute: 5000, burstCapacity: 7500 }
      },
      perEndpoint: {
        '/api/v1/search': { requestsPerMinute: 1000 },
        '/api/v1/ai/generate': { requestsPerMinute: 100 },
        '/api/v1/auth/login': { requestsPerMinute: 10 }
      }
    };
  }
  
  async checkRateLimit(clientId, endpoint, userTier = 'free') {
    const now = Date.now();
    const windowStart = now - 60000; // 1-minute window
    
    // Check global rate limit
    if (!(await this.checkGlobalLimit(now))) {
      throw new RateLimitError('Global rate limit exceeded');
    }
    
    // Check user-specific rate limit
    if (!(await this.checkUserLimit(clientId, userTier, windowStart))) {
      throw new RateLimitError('User rate limit exceeded');
    }
    
    // Check endpoint-specific rate limit
    if (!(await this.checkEndpointLimit(endpoint, windowStart))) {
      throw new RateLimitError('Endpoint rate limit exceeded');
    }
    
    return true;
  }
  
  async checkGlobalLimit(now) {
    const key = 'rate_limit:global';
    const limit = this.limits.global;
    
    const pipeline = this.redis.pipeline();
    pipeline.zremrangebyscore(key, 0, now - 1000); // Remove old entries
    pipeline.zcard(key);
    pipeline.zadd(key, now, `${now}-${Math.random()}`);
    pipeline.expire(key, 60);
    
    const results = await pipeline.exec();
    const currentCount = results[1][1];
    
    return currentCount < limit.requestsPerSecond;
  }
  
  async checkUserLimit(clientId, userTier, windowStart) {
    const key = `rate_limit:user:${clientId}`;
    const limit = this.limits.perUser[userTier];
    
    const pipeline = this.redis.pipeline();
    pipeline.zremrangebyscore(key, 0, windowStart);
    pipeline.zcard(key);
    pipeline.zadd(key, Date.now(), `${Date.now()}-${Math.random()}`);
    pipeline.expire(key, 300); // 5-minute expiry
    
    const results = await pipeline.exec();
    const currentCount = results[1][1];
    
    return currentCount < limit.requestsPerMinute;
  }
  
  async checkEndpointLimit(endpoint, windowStart) {
    const key = `rate_limit:endpoint:${endpoint.replace(/\//g, ':')}`;
    const limit = this.limits.perEndpoint[endpoint];
    
    if (!limit) return true;
    
    const pipeline = this.redis.pipeline();
    pipeline.zremrangebyscore(key, 0, windowStart);
    pipeline.zcard(key);
    pipeline.zadd(key, Date.now(), `${Date.now()}-${Math.random()}`);
    pipeline.expire(key, 300);
    
    const results = await pipeline.exec();
    const currentCount = results[1][1];
    
    return currentCount < limit.requestsPerMinute;
  }
}
```

### DDoS Detection and Mitigation

#### Anomaly Detection
```javascript
class DDoSDetectionService {
  constructor(redisClient, alertService) {
    this.redis = redisClient;
    this.alertService = alertService;
    this.baselineMetrics = new Map();
  }
  
  async analyzeRequest(request) {
    const clientIP = this.getClientIP(request);
    const endpoint = request.path;
    const now = Date.now();
    
    // Update metrics
    await this.updateMetrics(clientIP, endpoint, now);
    
    // Check for anomalies
    const anomalies = await this.detectAnomalies(clientIP, endpoint, now);
    
    if (anomalies.length > 0) {
      await this.handleAnomalies(clientIP, anomalies);
    }
  }
  
  async updateMetrics(clientIP, endpoint, now) {
    const windowStart = now - 60000; // 1-minute window
    
    // Update IP metrics
    const ipKey = `metrics:ip:${clientIP}`;
    await this.redis.zadd(ipKey, now, `${endpoint}:${now}`);
    await this.redis.expire(ipKey, 300);
    
    // Update endpoint metrics
    const endpointKey = `metrics:endpoint:${endpoint}`;
    await this.redis.zadd(endpointKey, now, `${clientIP}:${now}`);
    await this.redis.expire(endpointKey, 300);
  }
  
  async detectAnomalies(clientIP, endpoint, now) {
    const anomalies = [];
    
    // Check for unusual request frequency from IP
    const ipRequestCount = await this.getRequestCountFromIP(clientIP, now);
    if (ipRequestCount > 1000) { // Threshold
      anomalies.push({
        type: 'high_frequency_ip',
        value: ipRequestCount,
        threshold: 1000
      });
    }
    
    // Check for unusual endpoint access patterns
    const endpointRequestCount = await this.getRequestCountForEndpoint(endpoint, now);
    const baseline = await this.getBaselineForEndpoint(endpoint);
    
    if (baseline && endpointRequestCount > baseline * 5) { // 5x baseline
      anomalies.push({
        type: 'endpoint_spike',
        value: endpointRequestCount,
        baseline: baseline
      });
    }
    
    return anomalies;
  }
  
  async handleAnomalies(clientIP, anomalies) {
    // Log anomalies
    await this.logAnomaly(clientIP, anomalies);
    
    // Apply mitigation strategies
    for (const anomaly of anomalies) {
      switch (anomaly.type) {
        case 'high_frequency_ip':
          await this.applyIPRateLimit(clientIP);
          break;
        case 'endpoint_spike':
          await this.applyEndpointProtection(anomaly.endpoint);
          break;
      }
    }
    
    // Send alerts
    await this.alertService.sendDDoSAlert({
      clientIP,
      anomalies,
      timestamp: new Date()
    });
  }
  
  async applyIPRateLimit(clientIP) {
    // Add IP to temporary blocklist
    const blockKey = `blocklist:ip:${clientIP}`;
    await this.redis.setex(blockKey, 300, 'true'); // 5-minute block
    
    // Add stricter rate limiting
    const rateLimitKey = `rate_limit:ip:${clientIP}`;
    await this.redis.setex(rateLimitKey, 300, '10'); // 10 requests per minute
  }
}
```

---

## Input Validation and Sanitization

### Request Validation Framework

#### Comprehensive Validation
```javascript
class RequestValidator {
  constructor() {
    this.schemas = new Map();
    this.setupSchemas();
  }
  
  setupSchemas() {
    // Search request schema
    this.schemas.set('search', {
      query: {
        type: 'string',
        required: true,
        minLength: 1,
        maxLength: 1000,
        sanitize: true
      },
      filters: {
        type: 'object',
        properties: {
          technologies: {
            type: 'array',
            items: { type: 'string', pattern: '^[a-zA-Z0-9_-]+$' }
          },
          versions: {
            type: 'array',
            items: { type: 'string', pattern: '^[0-9]+\.[0-9]+\.[0-9]+$' }
          }
        }
      },
      pagination: {
        type: 'object',
        properties: {
          page: { type: 'integer', minimum: 1, maximum: 1000 },
          pageSize: { type: 'integer', minimum: 1, maximum: 100 }
        }
      }
    });
  }
  
  async validate(schemaName, data) {
    const schema = this.schemas.get(schemaName);
    if (!schema) {
      throw new Error(`Schema '${schemaName}' not found`);
    }
    
    const errors = [];
    const sanitizedData = {};
    
    for (const [field, rules] of Object.entries(schema)) {
      try {
        const value = await this.validateField(field, data[field], rules);
        if (value !== undefined) {
          sanitizedData[field] = value;
        }
      } catch (error) {
        errors.push({
          field,
          message: error.message,
          code: error.code || 'VALIDATION_ERROR'
        });
      }
    }
    
    if (errors.length > 0) {
      throw new ValidationError(errors);
    }
    
    return sanitizedData;
  }
  
  async validateField(fieldName, value, rules) {
    // Check required fields
    if (rules.required && (value === undefined || value === null)) {
      throw new ValidationError(`Field '${fieldName}' is required`, 'REQUIRED_FIELD');
    }
    
    // Skip validation if field is not provided and not required
    if (value === undefined && !rules.required) {
      return undefined;
    }
    
    // Type validation
    if (rules.type && !this.validateType(value, rules.type)) {
      throw new ValidationError(`Field '${fieldName}' must be of type ${rules.type}`, 'INVALID_TYPE');
    }
    
    // String validations
    if (typeof value === 'string') {
      if (rules.minLength && value.length < rules.minLength) {
        throw new ValidationError(`Field '${fieldName}' must be at least ${rules.minLength} characters`, 'MIN_LENGTH');
      }
      
      if (rules.maxLength && value.length > rules.maxLength) {
        throw new ValidationError(`Field '${fieldName}' must not exceed ${rules.maxLength} characters`, 'MAX_LENGTH');
      }
      
      if (rules.pattern && !new RegExp(rules.pattern).test(value)) {
        throw new ValidationError(`Field '${fieldName}' format is invalid`, 'INVALID_FORMAT');
      }
      
      // Sanitize if required
      if (rules.sanitize) {
        value = this.sanitizeString(value);
      }
    }
    
    // Array validations
    if (rules.type === 'array' && Array.isArray(value)) {
      if (rules.items) {
        value = await Promise.all(
          value.map((item, index) => this.validateField(`${fieldName}[${index}]`, item, rules.items))
        );
      }
    }
    
    // Object validations
    if (rules.type === 'object' && typeof value === 'object') {
      if (rules.properties) {
        const validatedObject = {};
        for (const [subField, subRules] of Object.entries(rules.properties)) {
          const subValue = await this.validateField(`${fieldName}.${subField}`, value[subField], subRules);
          if (subValue !== undefined) {
            validatedObject[subField] = subValue;
          }
        }
        value = validatedObject;
      }
    }
    
    return value;
  }
  
  validateType(value, expectedType) {
    switch (expectedType) {
      case 'string':
        return typeof value === 'string';
      case 'number':
        return typeof value === 'number' && !isNaN(value);
      case 'integer':
        return Number.isInteger(value);
      case 'boolean':
        return typeof value === 'boolean';
      case 'array':
        return Array.isArray(value);
      case 'object':
        return typeof value === 'object' && !Array.isArray(value) && value !== null;
      default:
        return false;
    }
  }
  
  sanitizeString(value) {
    // Remove potentially dangerous characters
    return value
      .replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, '') // Remove script tags
      .replace(/javascript:/gi, '') // Remove javascript: protocol
      .replace(/on\w+\s*=/gi, '') // Remove event handlers
      .trim();
  }
}
```

### SQL Injection Prevention

#### Parameterized Queries
```javascript
class SecureQueryBuilder {
  constructor() {
    this.allowedTables = new Set(['users', 'content', 'search_history', 'analytics']);
    this.allowedColumns = new Set([
      'id', 'email', 'username', 'created_at', 'updated_at',
      'title', 'content', 'technology', 'version', 'query'
    ]);
  }
  
  buildSecureQuery(baseQuery, params = {}) {
    // Validate table names
    const sanitizedQuery = this.sanitizeTableNames(baseQuery);
    
    // Build parameterized query
    const { query, values } = this.buildParameterizedQuery(sanitizedQuery, params);
    
    return { query, values };
  }
  
  sanitizeTableNames(query) {
    // Extract table names and validate against whitelist
    const tableRegex = /\b(FROM|JOIN|INTO|UPDATE)\s+([a-zA-Z_][a-zA-Z0-9_]*)/gi;
    
    return query.replace(tableRegex, (match, keyword, tableName) => {
      if (this.allowedTables.has(tableName.toLowerCase())) {
        return `${keyword} ${tableName}`;
      }
      throw new SecurityError(`Table '${tableName}' is not allowed`);
    });
  }
  
  buildParameterizedQuery(query, params) {
    const values = [];
    let paramIndex = 1;
    
    // Replace parameters with placeholders
    const parameterizedQuery = query.replace(/\$(\w+)/g, (match, paramName) => {
      if (params[paramName] !== undefined) {
        values.push(params[paramName]);
        return `$${paramIndex++}`;
      }
      throw new SecurityError(`Parameter '${paramName}' not provided`);
    });
    
    return { query: parameterizedQuery, values };
  }
}
```

---

## Data Encryption

### Encryption at Rest

#### Database Encryption
```javascript
class DatabaseEncryptionService {
  constructor(masterKey) {
    this.masterKey = masterKey;
    this.algorithm = 'aes-256-gcm';
    this.keyDerivationInfo = 'docverse-database-encryption';
  }
  
  async encryptField(data, context = {}) {
    if (!data) return data;
    
    const dataString = typeof data === 'string' ? data : JSON.stringify(data);
    const iv = crypto.randomBytes(16);
    const key = await this.deriveKey(context);
    
    const cipher = crypto.createCipher(this.algorithm, key, iv);
    
    let encrypted = cipher.update(dataString, 'utf8', 'hex');
    encrypted += cipher.final('hex');
    
    const authTag = cipher.getAuthTag();
    
    return {
      encrypted,
      iv: iv.toString('hex'),
      authTag: authTag.toString('hex'),
      context
    };
  }
  
  async decryptField(encryptedData) {
    if (!encryptedData || !encryptedData.encrypted) {
      return encryptedData;
    }
    
    const key = await this.deriveKey(encryptedData.context);
    const iv = Buffer.from(encryptedData.iv, 'hex');
    const authTag = Buffer.from(encryptedData.authTag, 'hex');
    
    const decipher = crypto.createDecipher(this.algorithm, key, iv);
    decipher.setAuthTag(authTag);
    
    let decrypted = decipher.update(encryptedData.encrypted, 'hex', 'utf8');
    decrypted += decipher.final('utf8');
    
    try {
      return JSON.parse(decrypted);
    } catch {
      return decrypted;
    }
  }
  
  async deriveKey(context) {
    const contextString = JSON.stringify(context);
    return crypto.pbkdf2Sync(this.masterKey, contextString, 100000, 32, 'sha256');
  }
}
```

### Encryption in Transit

#### TLS Configuration
```javascript
class TLSConfigManager {
  constructor() {
    this.protocols = ['TLSv1.2', 'TLSv1.3'];
    this.cipherSuites = [
      'TLS_AES_256_GCM_SHA384',
      'TLS_CHACHA20_POLY1305_SHA256',
      'TLS_AES_128_GCM_SHA256'
    ];
  }
  
  getServerOptions() {
    return {
      minVersion: 'TLSv1.2',
      ciphers: this.cipherSuites.join(':'),
      honorCipherOrder: true,
      secureOptions: crypto.constants.SSL_OP_NO_SSLv3 | crypto.constants.SSL_OP_NO_TLSv1 | crypto.constants.SSL_OP_NO_TLSv1_1,
      certificate: this.loadCertificate(),
      privateKey: this.loadPrivateKey(),
      ca: this.loadCertificateAuthorities()
    };
  }
  
  loadCertificate() {
    return fs.readFileSync(process.env.TLS_CERT_PATH);
  }
  
  loadPrivateKey() {
    return fs.readFileSync(process.env.TLS_KEY_PATH);
  }
  
  loadCertificateAuthorities() {
    const caPath = process.env.TLS_CA_PATH;
    return caPath ? fs.readFileSync(caPath) : undefined;
  }
}
```

---

## Secure Communication

### Mutual TLS (mTLS)

#### Client Certificate Validation
```javascript
class MutualTLSValidator {
  constructor(caCertificates) {
    this.caCertificates = caCertificates;
    this.revokedCertificates = new Set();
  }
  
  async validateClientCertificate(cert) {
    // Check certificate chain
    if (!this.validateCertificateChain(cert)) {
      throw new SecurityError('Invalid certificate chain');
    }
    
    // Check revocation status
    const serialNumber = cert.serialNumber;
    if (this.revokedCertificates.has(serialNumber)) {
      throw new SecurityError('Certificate has been revoked');
    }
    
    // Check expiration
    const now = new Date();
    if (cert.validTo < now) {
      throw new SecurityError('Certificate has expired');
    }
    
    if (cert.validFrom > now) {
      throw new SecurityError('Certificate is not yet valid');
    }
    
    // Extract client identity
    return this.extractClientIdentity(cert);
  }
  
  validateCertificateChain(cert) {
    // Implement certificate chain validation
    // This would typically use a library like node-forge or openssl
    return true; // Simplified for example
  }
  
  extractClientIdentity(cert) {
    const subject = cert.subject;
    return {
      commonName: subject.CN,
      organization: subject.O,
      organizationalUnit: subject.OU,
      email: subject.emailAddress
    };
  }
  
  async revokeCertificate(serialNumber) {
    this.revokedCertificates.add(serialNumber);
    
    // Update CRL (Certificate Revocation List)
    await this.updateCRL();
  }
}
```

---

## Audit Logging and Monitoring

### Security Event Logging

#### Comprehensive Audit Logger
```javascript
class SecurityAuditLogger {
  constructor(logService) {
    this.logService = logService;
    this.sensitiveFields = new Set(['password', 'apiKey', 'token', 'secret']);
  }
  
  async logSecurityEvent(eventType, details, context = {}) {
    const auditEvent = {
      eventType,
      timestamp: new Date().toISOString(),
      details: this.sanitizeDetails(details),
      context: this.sanitizeContext(context),
      requestId: context.requestId,
      userId: context.userId,
      clientIP: context.clientIP,
      userAgent: context.userAgent,
      severity: this.determineSeverity(eventType)
    };
    
    // Log to secure audit store
    await this.logService.writeAuditLog(auditEvent);
    
    // Check for real-time alerts
    await this.checkForAlerts(auditEvent);
  }
  
  sanitizeDetails(details) {
    const sanitized = { ...details };
    
    for (const field of this.sensitiveFields) {
      if (sanitized[field]) {
        sanitized[field] = '***REDACTED***';
      }
    }
    
    return sanitized;
  }
  
  sanitizeContext(context) {
    // Remove sensitive information from context
    const { headers, ...safeContext } = context;
    
    if (headers) {
      const safeHeaders = { ...headers };
      delete safeHeaders.authorization;
      delete safeHeaders['x-api-key'];
      safeContext.headers = safeHeaders;
    }
    
    return safeContext;
  }
  
  determineSeverity(eventType) {
    const severityMap = {
      'authentication_success': 'info',
      'authentication_failure': 'warning',
      'authorization_denied': 'warning',
      'rate_limit_exceeded': 'warning',
      'suspicious_activity': 'high',
      'security_violation': 'critical',
      'data_breach': 'critical'
    };
    
    return severityMap[eventType] || 'info';
  }
  
  async checkForAlerts(event) {
    // Check for patterns that require immediate attention
    if (event.severity === 'critical') {
      await this.sendImmediateAlert(event);
    }
    
    // Check for repeated failures from same IP
    if (event.eventType === 'authentication_failure') {
      await this.checkForBruteForce(event);
    }
    
    // Check for unusual access patterns
    if (event.eventType === 'authorization_denied') {
      await this.checkForPrivilegeEscalation(event);
    }
  }
  
  async sendImmediateAlert(event) {
    await this.alertService.send({
      type: 'security_alert',
      severity: 'critical',
      event,
      timestamp: new Date()
    });
  }
}
```

### Security Monitoring Dashboard

#### Real-time Security Metrics
```javascript
class SecurityMonitoringService {
  constructor(metricsCollector, alertService) {
    this.metricsCollector = metricsCollector;
    this.alertService = alertService;
  }
  
  async getSecurityMetrics(timeframe = '1h') {
    const now = Date.now();
    const startTime = now - this.parseTimeframe(timeframe);
    
    const metrics = {
      authentication: {
        totalAttempts: await this.getMetricCount('authentication_attempt', startTime),
        successes: await this.getMetricCount('authentication_success', startTime),
        failures: await this.getMetricCount('authentication_failure', startTime),
        failureRate: 0
      },
      authorization: {
        totalRequests: await this.getMetricCount('authorization_request', startTime),
        granted: await this.getMetricCount('authorization_granted', startTime),
        denied: await this.getMetricCount('authorization_denied', startTime),
        denialRate: 0
      },
      rateLimiting: {
        totalRequests: await this.getMetricCount('api_request', startTime),
        limitedRequests: await this.getMetricCount('rate_limit_exceeded', startTime),
        limitingRate: 0
      },
      anomalies: {
        totalAnomalies: await this.getMetricCount('security_anomaly', startTime),
        byType: await this.getAnomalyBreakdown(startTime)
      }
    };
    
    // Calculate rates
    metrics.authentication.failureRate = 
      metrics.authentication.failures / metrics.authentication.totalAttempts;
    metrics.authorization.denialRate = 
      metrics.authorization.denied / metrics.authorization.totalRequests;
    metrics.rateLimiting.limitingRate = 
      metrics.rateLimiting.limitedRequests / metrics.rateLimiting.totalRequests;
    
    return metrics;
  }
  
  async getMetricCount(metricType, startTime) {
    return this.metricsCollector.count({
      type: metricType,
      timestamp: { $gte: startTime }
    });
  }
  
  async getAnomalyBreakdown(startTime) {
    const pipeline = [
      { $match: { type: 'security_anomaly', timestamp: { $gte: startTime } } },
      { $group: { _id: '$anomalyType', count: { $sum: 1 } } },
      { $sort: { count: -1 } }
    ];
    
    return this.metricsCollector.aggregate(pipeline);
  }
  
  parseTimeframe(timeframe) {
    const units = {
      's': 1000,
      'm': 60 * 1000,
      'h': 60 * 60 * 1000,
      'd': 24 * 60 * 60 * 1000
    };
    
    const match = timeframe.match(/^(\d+)([smhd])$/);
    if (!match) {
      throw new Error(`Invalid timeframe: ${timeframe}`);
    }
    
    const [, amount, unit] = match;
    return parseInt(amount) * units[unit];
  }
}
```

---

## Security Best Practices

### API Security Checklist

#### Development Phase
- [ ] Implement input validation for all API endpoints
- [ ] Use parameterized queries to prevent SQL injection
- [ ] Sanitize all user inputs to prevent XSS
- [ ] Implement proper error handling without information leakage
- [ ] Use HTTPS for all API communications
- [ ] Implement rate limiting and throttling
- [ ] Add security headers (CSP, HSTS, X-Frame-Options)
- [ ] Implement CORS policies correctly
- [ ] Use secure cookie settings
- [ ] Implement proper session management

#### Deployment Phase
- [ ] Configure TLS with strong cipher suites
- [ ] Implement mutual TLS for service-to-service communication
- [ ] Set up Web Application Firewall (WAF)
- [ ] Configure DDoS protection
- [ ] Implement IP whitelisting for admin endpoints
- [ ] Set up log aggregation and monitoring
- [ ] Configure automated security scanning
- [ ] Implement backup and recovery procedures
- [ ] Set up disaster recovery plans
- [ ] Conduct security penetration testing

#### Operational Phase
- [ ] Regularly update dependencies and patch vulnerabilities
- [ ] Monitor security events and alerts
- [ ] Conduct regular security audits
- [ ] Review and update access controls
- [ ] Monitor API usage patterns for anomalies
- [ ] Maintain and test incident response procedures
- [ ] Regular security training for development team
- [ ] Document and review security policies
- [ ] Implement security metrics and KPIs
- [ ] Regular security assessments and penetration tests

### Security Incident Response

#### Incident Response Plan
```javascript
class SecurityIncidentResponse {
  constructor(alertService, notificationService, containmentService) {
    this.alertService = alertService;
    this.notificationService = notificationService;
    this.containmentService = containmentService;
  }
  
  async handleSecurityIncident(incident) {
    // Step 1: Triage and Assessment
    const severity = this.assessSeverity(incident);
    
    // Step 2: Containment
    await this.containIncident(incident, severity);
    
    // Step 3: Investigation
    const investigation = await this.investigateIncident(incident);
    
    // Step 4: Resolution
    await this.resolveIncident(incident, investigation);
    
    // Step 5: Post-Incident Review
    await this.postIncidentReview(incident, investigation);
  }
  
  assessSeverity(incident) {
    const severityFactors = {
      dataExposure: incident.type === 'data_breach' ? 3 : 0,
      systemCompromise: incident.type === 'system_compromise' ? 3 : 0,
      userImpact: incident.affectedUsers > 1000 ? 2 : incident.affectedUsers > 100 ? 1 : 0,
      businessImpact: this.assessBusinessImpact(incident)
    };
    
    const totalScore = Object.values(severityFactors).reduce((sum, score) => sum + score, 0);
    
    if (totalScore >= 6) return 'critical';
    if (totalScore >= 4) return 'high';
    if (totalScore >= 2) return 'medium';
    return 'low';
  }
  
  async containIncident(incident, severity) {
    switch (severity) {
      case 'critical':
        await this.containmentService.blockIP(incident.sourceIP);
        await this.containmentService.disableUserAccounts(incident.affectedUsers);
        await this.containmentService.isolateServices(incident.affectedServices);
        break;
      case 'high':
        await this.containmentService.rateLimitIP(incident.sourceIP);
        await this.containmentService.monitorAccounts(incident.affectedUsers);
        break;
      case 'medium':
        await this.containmentService.enhancedMonitoring(incident.sourceIP);
        break;
    }
    
    // Notify security team
    await this.notificationService.sendSecurityAlert({
      incident,
      severity,
      actions: 'containment_initiated'
    });
  }
}
```

---

## Conclusion

This security guide provides a comprehensive framework for securing the DocVerse-AI API platform. The implementation covers all major security aspects:

1. **Multi-layered Authentication**: JWT tokens, API keys, and mutual TLS
2. **Granular Authorization**: Role-based and resource-based access control
3. **Advanced Threat Protection**: Rate limiting, DDoS detection, and anomaly detection
4. **Data Protection**: Encryption at rest and in transit, secure key management
5. **Comprehensive Monitoring**: Audit logging, security metrics, and incident response
6. **Input Validation**: Protection against injection attacks and data tampering

Following these security practices will ensure that the DocVerse-AI API platform maintains enterprise-grade security standards while providing excellent performance and usability for legitimate users.

The security framework is designed to be extensible and adaptable to emerging threats, with regular updates and improvements based on security research and incident analysis.