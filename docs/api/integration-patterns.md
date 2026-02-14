# DocVerse-AI API Integration Patterns and Best Practices

## Table of Contents
1. [Client Integration Guidelines](#client-integration-guidelines)
2. [API Client SDK Patterns](#api-client-sdk-patterns)
3. [Error Handling and Retry Strategies](#error-handling-and-retry-strategies)
4. [Caching Implementation Patterns](#caching-implementation-patterns)
5. [Rate Limiting Implementation](#rate-limiting-implementation)
6. [Authentication Flow Patterns](#authentication-flow-patterns)
7. [WebSocket Integration](#websocket-integration)
8. [Mobile App Integration](#mobile-app-integration)
9. [Third-Party Integration](#third-party-integration)
10. [Testing API Integrations](#testing-api-integrations)

---

## Client Integration Guidelines

### General Integration Principles

1. **Follow RESTful Conventions**: Use appropriate HTTP methods and status codes
2. **Handle Authentication**: Implement proper JWT token management
3. **Respect Rate Limits**: Implement client-side rate limiting
4. **Use Proper Error Handling**: Handle all error scenarios gracefully
5. **Implement Caching**: Cache responses appropriately to reduce load
6. **Use HTTPS**: All API calls must be over HTTPS

### Request/Response Handling

#### Request Headers
```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer {jwt_token}
X-Client-ID: {client_identifier}
X-Request-ID: {unique_request_id}
User-Agent: {client_name}/{version}
```

#### Response Handling
```javascript
// Example response handling pattern
async function handleApiResponse(response) {
  const requestId = response.headers.get('X-Request-ID');
  
  if (!response.ok) {
    const error = await response.json();
    logError(error, requestId);
    throw new ApiError(error.error.code, error.error.message);
  }
  
  const data = await response.json();
  logSuccess(data, requestId);
  return data;
}
```

---

## API Client SDK Patterns

### JavaScript/TypeScript SDK

#### Base Client Class
```typescript
export class DocVerseAPIClient {
  private baseURL: string;
  private apiKey: string;
  private retryConfig: RetryConfig;
  private cache: Map<string, CacheEntry>;
  
  constructor(config: ClientConfig) {
    this.baseURL = config.baseURL;
    this.apiKey = config.apiKey;
    this.retryConfig = config.retry || { maxRetries: 3, backoffMs: 1000 };
    this.cache = new Map();
  }
  
  private async request<T>(
    endpoint: string,
    options: RequestOptions = {}
  ): Promise<ApiResponse<T>> {
    const url = `${this.baseURL}${endpoint}`;
    const requestId = generateRequestId();
    
    const headers = {
      'Content-Type': 'application/json',
      'Accept': 'application/json',
      'Authorization': `Bearer ${this.apiKey}`,
      'X-Client-ID': 'docverse-js-sdk',
      'X-Request-ID': requestId,
      ...options.headers
    };
    
    try {
      const response = await this.executeWithRetry(
        () => fetch(url, { ...options, headers }),
        this.retryConfig
      );
      
      return await this.handleResponse<T>(response);
    } catch (error) {
      this.logError(error, requestId);
      throw error;
    }
  }
  
  private async executeWithRetry<T>(
    operation: () => Promise<T>,
    config: RetryConfig
  ): Promise<T> {
    let lastError: Error;
    
    for (let attempt = 1; attempt <= config.maxRetries; attempt++) {
      try {
        return await operation();
      } catch (error) {
        lastError = error;
        
        if (attempt === config.maxRetries || !this.isRetryableError(error)) {
          throw error;
        }
        
        const delay = config.backoffMs * Math.pow(2, attempt - 1);
        await this.sleep(delay);
      }
    }
    
    throw lastError;
  }
  
  private isRetryableError(error: Error): boolean {
    if (error instanceof ApiError) {
      return [429, 502, 503, 504].includes(error.statusCode);
    }
    return false;
  }
  
  private sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}
```

#### Search Service Client
```typescript
export class SearchService extends DocVerseAPIClient {
  async search(request: SearchRequest): Promise<SearchResponse> {
    return this.request<SearchResponse>('/search', {
      method: 'POST',
      body: JSON.stringify(request)
    });
  }
  
  async getSuggestions(query: string, limit = 10): Promise<SuggestionsResponse> {
    return this.request<SuggestionsResponse>(`/suggestions?q=${encodeURIComponent(query)}&limit=${limit}`);
  }
  
  async getPopularSearches(options: PopularSearchesOptions = {}): Promise<PopularSearchesResponse> {
    const params = new URLSearchParams();
    if (options.technology) params.append('technology', options.technology);
    if (options.timeframe) params.append('timeframe', options.timeframe);
    if (options.limit) params.append('limit', options.limit.toString());
    
    return this.request<PopularSearchesResponse>(`/popular?${params}`);
  }
}
```

### Python SDK

#### Base Client
```python
import requests
import time
from typing import Dict, Any, Optional, TypeVar, Generic
from dataclasses import dataclass
from urllib.parse import urljoin

T = TypeVar('T')

@dataclass
class RetryConfig:
    max_retries: int = 3
    backoff_factor: float = 1.0
    retry_status_codes: list = None
    
    def __post_init__(self):
        if self.retry_status_codes is None:
            self.retry_status_codes = [429, 502, 503, 504]

class DocVerseAPIClient:
    def __init__(self, base_url: str, api_key: str, retry_config: RetryConfig = None):
        self.base_url = base_url.rstrip('/')
        self.api_key = api_key
        self.retry_config = retry_config or RetryConfig()
        self.session = requests.Session()
        
    def _make_request(self, method: str, endpoint: str, **kwargs) -> requests.Response:
        url = urljoin(self.base_url, endpoint)
        headers = {
            'Content-Type': 'application/json',
            'Accept': 'application/json',
            'Authorization': f'Bearer {self.api_key}',
            'X-Client-ID': 'docverse-python-sdk',
            **kwargs.pop('headers', {})
        }
        
        return self._execute_with_retry(
            lambda: self.session.request(method, url, headers=headers, **kwargs)
        )
    
    def _execute_with_retry(self, operation) -> requests.Response:
        last_exception = None
        
        for attempt in range(1, self.retry_config.max_retries + 1):
            try:
                response = operation()
                if response.status_code not in self.retry_config.retry_status_codes:
                    return response
                last_exception = requests.HTTPError(f"HTTP {response.status_code}")
            except requests.RequestException as e:
                last_exception = e
            
            if attempt == self.retry_config.max_retries:
                break
                
            delay = self.retry_config.backoff_factor * (2 ** (attempt - 1))
            time.sleep(delay)
        
        raise last_exception
    
    def _handle_response(self, response: requests.Response) -> Dict[str, Any]:
        response.raise_for_status()
        return response.json()
```

---

## Error Handling and Retry Strategies

### Error Classification

#### Retryable Errors
- `429 Too Many Requests`
- `502 Bad Gateway`
- `503 Service Unavailable`
- `504 Gateway Timeout`

#### Non-Retryable Errors
- `400 Bad Request`
- `401 Unauthorized`
- `403 Forbidden`
- `404 Not Found`
- `409 Conflict`

### Exponential Backoff Implementation

```javascript
class ExponentialBackoff {
  constructor(options = {}) {
    this.maxRetries = options.maxRetries || 3;
    this.baseDelay = options.baseDelay || 1000;
    this.maxDelay = options.maxDelay || 30000;
    this.jitter = options.jitter || true;
  }
  
  async execute(operation) {
    let lastError;
    
    for (let attempt = 1; attempt <= this.maxRetries; attempt++) {
      try {
        return await operation();
      } catch (error) {
        lastError = error;
        
        if (!this.isRetryableError(error) || attempt === this.maxRetries) {
          throw error;
        }
        
        const delay = this.calculateDelay(attempt);
        await this.sleep(delay);
      }
    }
    
    throw lastError;
  }
  
  calculateDelay(attempt) {
    let delay = this.baseDelay * Math.pow(2, attempt - 1);
    delay = Math.min(delay, this.maxDelay);
    
    if (this.jitter) {
      delay *= (0.5 + Math.random() * 0.5);
    }
    
    return delay;
  }
  
  isRetryableError(error) {
    if (error.statusCode) {
      return [429, 502, 503, 504].includes(error.statusCode);
    }
    return false;
  }
  
  sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}
```

---

## Caching Implementation Patterns

### Multi-Level Caching Strategy

#### Client-Side Caching
```javascript
class CacheManager {
  constructor(options = {}) {
    this.memoryCache = new Map();
    this.maxMemoryItems = options.maxMemoryItems || 100;
    this.defaultTTL = options.defaultTTL || 300000; // 5 minutes
  }
  
  async get(key) {
    // Check memory cache first
    const memoryItem = this.memoryCache.get(key);
    if (memoryItem && !this.isExpired(memoryItem)) {
      return memoryItem.data;
    }
    
    // Check persistent cache (localStorage/sessionStorage)
    const persistentItem = this.getPersistentCache(key);
    if (persistentItem && !this.isExpired(persistentItem)) {
      // Move to memory cache
      this.memoryCache.set(key, persistentItem);
      return persistentItem.data;
    }
    
    return null;
  }
  
  async set(key, data, ttl = this.defaultTTL) {
    const item = {
      data,
      timestamp: Date.now(),
      ttl
    };
    
    // Set in memory cache
    this.memoryCache.set(key, item);
    
    // Evict old items if cache is full
    if (this.memoryCache.size > this.maxMemoryItems) {
      this.evictOldest();
    }
    
    // Set in persistent cache for long-term storage
    if (ttl > this.defaultTTL) {
      this.setPersistentCache(key, item);
    }
  }
  
  isExpired(item) {
    return Date.now() - item.timestamp > item.ttl;
  }
  
  evictOldest() {
    let oldestKey = null;
    let oldestTime = Infinity;
    
    for (const [key, item] of this.memoryCache.entries()) {
      if (item.timestamp < oldestTime) {
        oldestTime = item.timestamp;
        oldestKey = key;
      }
    }
    
    if (oldestKey) {
      this.memoryCache.delete(oldestKey);
    }
  }
}
```

#### Cache Invalidation
```javascript
class CacheInvalidationManager {
  constructor(cacheManager) {
    this.cacheManager = cacheManager;
    this.invalidationPatterns = new Map();
  }
  
  registerInvalidationPattern(eventType, pattern) {
    this.invalidationPatterns.set(eventType, pattern);
  }
  
  handleEvent(event) {
    const pattern = this.invalidationPatterns.get(event.type);
    if (pattern) {
      this.invalidateByPattern(pattern, event.data);
    }
  }
  
  invalidateByPattern(pattern, eventData) {
    for (const [key, value] of this.cacheManager.memoryCache.entries()) {
      if (this.matchesPattern(key, pattern, eventData)) {
        this.cacheManager.memoryCache.delete(key);
      }
    }
  }
  
  matchesPattern(key, pattern, eventData) {
    // Implement pattern matching logic
    // Example: invalidate all search results for a specific technology
    if (pattern.type === 'technology_search') {
      return key.includes(`technology:${eventData.technologyId}`);
    }
    return false;
  }
}
```

---

## Rate Limiting Implementation

### Token Bucket Algorithm
```javascript
class RateLimiter {
  constructor(options = {}) {
    this.maxTokens = options.maxTokens || 100;
    this.refillRate = options.refillRate || 10; // tokens per second
    this.tokens = this.maxTokens;
    this.lastRefill = Date.now();
  }
  
  async consume(tokens = 1) {
    this.refill();
    
    if (this.tokens >= tokens) {
      this.tokens -= tokens;
      return true;
    }
    
    return false;
  }
  
  refill() {
    const now = Date.now();
    const timePassed = (now - this.lastRefill) / 1000;
    const tokensToAdd = timePassed * this.refillRate;
    
    this.tokens = Math.min(this.maxTokens, this.tokens + tokensToAdd);
    this.lastRefill = now;
  }
  
  async waitForTokens(tokens = 1) {
    while (!(await this.consume(tokens))) {
      const waitTime = (tokens - this.tokens) / this.refillRate * 1000;
      await this.sleep(waitTime);
    }
  }
  
  sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}
```

### Distributed Rate Limiting
```javascript
class DistributedRateLimiter {
  constructor(redisClient, options = {}) {
    this.redis = redisClient;
    this.windowSize = options.windowSize || 60000; // 1 minute
    this.maxRequests = options.maxRequests || 100;
  }
  
  async isAllowed(clientId) {
    const now = Date.now();
    const windowStart = now - this.windowSize;
    const key = `rate_limit:${clientId}`;
    
    const pipeline = this.redis.pipeline();
    
    // Remove expired entries
    pipeline.zremrangebyscore(key, 0, windowStart);
    
    // Add current request
    pipeline.zadd(key, now, `${now}-${Math.random()}`);
    
    // Count requests in window
    pipeline.zcard(key);
    
    // Set expiration
    pipeline.expire(key, Math.ceil(this.windowSize / 1000));
    
    const results = await pipeline.exec();
    const requestCount = results[2][1];
    
    return requestCount <= this.maxRequests;
  }
}
```

---

## Authentication Flow Patterns

### JWT Token Management
```javascript
class AuthManager {
  constructor(options = {}) {
    this.tokenRefreshThreshold = options.tokenRefreshThreshold || 300000; // 5 minutes
    this.tokenStorage = options.tokenStorage || localStorage;
    this.refreshTokenPromise = null;
  }
  
  async getAccessToken() {
    const tokenData = this.getStoredTokenData();
    
    if (!tokenData) {
      throw new Error('No authentication token found');
    }
    
    if (this.shouldRefreshToken(tokenData)) {
      await this.refreshToken();
    }
    
    return this.getStoredTokenData().accessToken;
  }
  
  shouldRefreshToken(tokenData) {
    const now = Date.now();
    const expiresAt = tokenData.expiresAt;
    return (expiresAt - now) <= this.tokenRefreshThreshold;
  }
  
  async refreshToken() {
    // Prevent multiple simultaneous refresh attempts
    if (this.refreshTokenPromise) {
      return this.refreshTokenPromise;
    }
    
    this.refreshTokenPromise = this.doRefreshToken();
    
    try {
      await this.refreshTokenPromise;
    } finally {
      this.refreshTokenPromise = null;
    }
  }
  
  async doRefreshToken() {
    const tokenData = this.getStoredTokenData();
    
    try {
      const response = await fetch('/api/v1/auth/refresh', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          refreshToken: tokenData.refreshToken
        })
      });
      
      if (!response.ok) {
        throw new Error('Token refresh failed');
      }
      
      const newTokenData = await response.json();
      this.storeTokenData(newTokenData.data);
    } catch (error) {
      // Clear invalid tokens
      this.clearTokenData();
      throw error;
    }
  }
  
  getStoredTokenData() {
    try {
      return JSON.parse(this.tokenStorage.getItem('auth_tokens'));
    } catch {
      return null;
    }
  }
  
  storeTokenData(tokenData) {
    this.tokenStorage.setItem('auth_tokens', JSON.stringify(tokenData));
  }
  
  clearTokenData() {
    this.tokenStorage.removeItem('auth_tokens');
  }
}
```

---

## WebSocket Integration

### Real-time Notifications
```javascript
class WebSocketManager {
  constructor(url, options = {}) {
    this.url = url;
    this.reconnectAttempts = 0;
    this.maxReconnectAttempts = options.maxReconnectAttempts || 5;
    this.reconnectDelay = options.reconnectDelay || 1000;
    this.heartbeatInterval = options.heartbeatInterval || 30000;
    this.eventHandlers = new Map();
    this.heartbeatTimer = null;
  }
  
  connect() {
    this.ws = new WebSocket(this.url);
    
    this.ws.onopen = () => {
      console.log('WebSocket connected');
      this.reconnectAttempts = 0;
      this.startHeartbeat();
      this.emit('connected');
    };
    
    this.ws.onmessage = (event) => {
      this.handleMessage(event.data);
    };
    
    this.ws.onclose = () => {
      console.log('WebSocket disconnected');
      this.stopHeartbeat();
      this.emit('disconnected');
      this.scheduleReconnect();
    };
    
    this.ws.onerror = (error) => {
      console.error('WebSocket error:', error);
      this.emit('error', error);
    };
  }
  
  handleMessage(data) {
    try {
      const message = JSON.parse(data);
      
      switch (message.type) {
        case 'notification':
          this.emit('notification', message.data);
          break;
        case 'heartbeat':
          this.respondToHeartbeat(message);
          break;
        default:
          this.emit('message', message);
      }
    } catch (error) {
      console.error('Error parsing WebSocket message:', error);
    }
  }
  
  send(message) {
    if (this.ws && this.ws.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify(message));
    }
  }
  
  on(event, handler) {
    if (!this.eventHandlers.has(event)) {
      this.eventHandlers.set(event, []);
    }
    this.eventHandlers.get(event).push(handler);
  }
  
  emit(event, data) {
    const handlers = this.eventHandlers.get(event);
    if (handlers) {
      handlers.forEach(handler => handler(data));
    }
  }
  
  startHeartbeat() {
    this.heartbeatTimer = setInterval(() => {
      this.send({ type: 'heartbeat', timestamp: Date.now() });
    }, this.heartbeatInterval);
  }
  
  stopHeartbeat() {
    if (this.heartbeatTimer) {
      clearInterval(this.heartbeatTimer);
      this.heartbeatTimer = null;
    }
  }
  
  scheduleReconnect() {
    if (this.reconnectAttempts < this.maxReconnectAttempts) {
      const delay = this.reconnectDelay * Math.pow(2, this.reconnectAttempts);
      setTimeout(() => {
        this.reconnectAttempts++;
        this.connect();
      }, delay);
    }
  }
}
```

---

## Mobile App Integration

### React Native Integration
```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';
import { Platform } from 'react-native';

class MobileAPIClient extends DocVerseAPIClient {
  constructor(config) {
    super({
      ...config,
      baseURL: config.baseURL,
      apiKey: config.apiKey,
      storage: new MobileStorage()
    });
  }
  
  // Mobile-specific request handling
  async request(endpoint, options = {}) {
    // Add mobile-specific headers
    const headers = {
      ...options.headers,
      'X-Platform': Platform.OS,
      'X-App-Version': config.appVersion,
      'X-Device-ID': await this.getDeviceId()
    };
    
    return super.request(endpoint, { ...options, headers });
  }
  
  async getDeviceId() {
    try {
      let deviceId = await AsyncStorage.getItem('device_id');
      if (!deviceId) {
        deviceId = this.generateDeviceId();
        await AsyncStorage.setItem('device_id', deviceId);
      }
      return deviceId;
    } catch (error) {
      console.error('Error getting device ID:', error);
      return 'unknown';
    }
  }
  
  generateDeviceId() {
    return 'mobile_' + Math.random().toString(36).substr(2, 9);
  }
}

class MobileStorage {
  async getItem(key) {
    try {
      return await AsyncStorage.getItem(key);
    } catch (error) {
      console.error('Storage get error:', error);
      return null;
    }
  }
  
  async setItem(key, value) {
    try {
      await AsyncStorage.setItem(key, value);
    } catch (error) {
      console.error('Storage set error:', error);
    }
  }
  
  async removeItem(key) {
    try {
      await AsyncStorage.removeItem(key);
    } catch (error) {
      console.error('Storage remove error:', error);
    }
  }
}
```

---

## Third-Party Integration

### Webhook Handler
```javascript
class WebhookHandler {
  constructor(secret) {
    this.secret = secret;
    this.handlers = new Map();
  }
  
  registerHandler(eventType, handler) {
    this.handlers.set(eventType, handler);
  }
  
  async handleWebhook(req, res) {
    try {
      // Verify webhook signature
      const signature = req.headers['x-webhook-signature'];
      if (!this.verifySignature(req.body, signature)) {
        return res.status(401).json({ error: 'Invalid signature' });
      }
      
      const event = req.body;
      const handler = this.handlers.get(event.eventType);
      
      if (handler) {
        await handler(event);
      }
      
      res.status(200).json({ received: true });
    } catch (error) {
      console.error('Webhook handling error:', error);
      res.status(500).json({ error: 'Internal server error' });
    }
  }
  
  verifySignature(payload, signature) {
    const crypto = require('crypto');
    const expectedSignature = crypto
      .createHmac('sha256', this.secret)
      .update(JSON.stringify(payload))
      .digest('hex');
    
    return `sha256=${expectedSignature}` === signature;
  }
}
```

---

## Testing API Integrations

### Integration Testing Framework
```javascript
class APITestFramework {
  constructor(baseURL, apiKey) {
    this.baseURL = baseURL;
    this.apiKey = apiKey;
    this.testResults = [];
  }
  
  async runTest(testName, testFunction) {
    const startTime = Date.now();
    
    try {
      await testFunction();
      const duration = Date.now() - startTime;
      
      this.testResults.push({
        name: testName,
        status: 'passed',
        duration,
        timestamp: new Date().toISOString()
      });
      
      console.log(`✅ ${testName} - PASSED (${duration}ms)`);
    } catch (error) {
      const duration = Date.now() - startTime;
      
      this.testResults.push({
        name: testName,
        status: 'failed',
        duration,
        error: error.message,
        timestamp: new Date().toISOString()
      });
      
      console.error(`❌ ${testName} - FAILED: ${error.message}`);
    }
  }
  
  async testSearchEndpoint() {
    const response = await fetch(`${this.baseURL}/search`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${this.apiKey}`
      },
      body: JSON.stringify({
        query: 'react hooks',
        pagination: { page: 1, pageSize: 10 }
      })
    });
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }
    
    const data = await response.json();
    
    if (!data.success) {
      throw new Error(`API error: ${data.error.message}`);
    }
    
    if (!data.data.results || data.data.results.length === 0) {
      throw new Error('No search results returned');
    }
  }
  
  async testRateLimiting() {
    const promises = [];
    
    // Make 10 concurrent requests
    for (let i = 0; i < 10; i++) {
      promises.push(
        fetch(`${this.baseURL}/search`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${this.apiKey}`
          },
          body: JSON.stringify({
            query: `test query ${i}`,
            pagination: { page: 1, pageSize: 1 }
          })
        })
      );
    }
    
    const responses = await Promise.all(promises);
    const rateLimitedResponses = responses.filter(r => r.status === 429);
    
    if (rateLimitedResponses.length === 0) {
      console.warn('⚠️  No rate limiting detected (this might be expected)');
    }
  }
  
  generateReport() {
    const passed = this.testResults.filter(r => r.status === 'passed').length;
    const failed = this.testResults.filter(r => r.status === 'failed').length;
    const totalDuration = this.testResults.reduce((sum, r) => sum + r.duration, 0);
    
    return {
      summary: {
        total: this.testResults.length,
        passed,
        failed,
        totalDuration
      },
      results: this.testResults
    };
  }
}
```

---

## Conclusion

This integration patterns and best practices guide provides comprehensive guidance for integrating with the DocVerse-AI APIs. The patterns and examples cover:

1. **Client SDK Implementation**: Ready-to-use patterns for JavaScript, TypeScript, and Python
2. **Error Handling**: Robust error handling with exponential backoff and retry logic
3. **Caching Strategies**: Multi-level caching with intelligent invalidation
4. **Rate Limiting**: Both client-side and distributed rate limiting implementations
5. **Authentication**: JWT token management with automatic refresh
6. **Real-time Communication**: WebSocket integration for live updates
7. **Mobile Integration**: Platform-specific considerations for mobile apps
8. **Testing**: Comprehensive testing framework for API integrations

Following these patterns will ensure reliable, performant, and maintainable integrations with the DocVerse-AI platform. The examples are production-ready and can be adapted to specific use cases and requirements.