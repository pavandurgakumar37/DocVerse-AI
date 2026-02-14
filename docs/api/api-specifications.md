# DocVerse-AI REST API Specifications

## Table of Contents
1. [API Design Standards and Conventions](#api-design-standards-and-conventions)
2. [API Gateway Specifications](#api-gateway-specifications)
3. [Core Service APIs](#core-service-apis)
   - [Search Service API](#search-service-api)
   - [Version Resolution Service API](#version-resolution-service-api)
   - [Documentation Aggregation Service API](#documentation-aggregation-service-api)
   - [AI Orchestration Service API](#ai-orchestration-service-api)
   - [Agent Service API](#agent-service-api)
   - [User Management Service API](#user-management-service-api)
   - [Analytics Service API](#analytics-service-api)
   - [Notification Service API](#notification-service-api)
   - [Collaboration Service API](#collaboration-service-api)
4. [Authentication and Authorization](#authentication-and-authorization)
5. [Error Handling Standards](#error-handling-standards)
6. [Pagination, Filtering, and Sorting](#pagination-filtering-and-sorting)
7. [Inter-Service Communication](#inter-service-communication)
8. [Webhook Specifications](#webhook-specifications)
9. [Rate Limiting and Caching](#rate-limiting-and-caching)
10. [OpenAPI Specifications](#openapi-specifications)

---

## API Design Standards and Conventions

### RESTful Design Principles

1. **Resource-Oriented URLs**: Use nouns to represent resources
2. **HTTP Methods**: Use appropriate HTTP methods for operations
   - `GET`: Retrieve resources
   - `POST`: Create new resources
   - `PUT`: Update entire resources
   - `PATCH`: Partial updates
   - `DELETE`: Remove resources

3. **URI Structure**: `/api/v{major_version}/{resource}/{id}/{sub-resource}`

### API Versioning Strategy

Following the system design, we implement URI path versioning:
- `/api/v1/search` - Version 1 of Search API
- `/api/v2/search` - Version 2 of Search API (breaking changes)

Versioning rules:
- Major version increments for breaking changes
- Minor versions for backward-compatible additions
- Support at least 2 previous major versions
- 12-month deprecation notice period

### Request/Response Formats

#### Standard Request Headers
```
Content-Type: application/json
Accept: application/json
Authorization: Bearer {jwt_token}
X-Client-ID: {client_identifier}
X-Request-ID: {unique_request_id}
```

#### Standard Response Headers
```
Content-Type: application/json
X-API-Version: {api_version}
X-Rate-Limit-Remaining: {remaining_requests}
X-Rate-Limit-Reset: {reset_timestamp}
Cache-Control: {cache_directives}
```

### Response Format Standards

#### Success Response
```json
{
  "success": true,
  "data": {
    // Response payload
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z",
    "requestId": "req_123456789",
    "version": "v1"
  }
}
```

#### Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input parameters",
    "details": [
      {
        "field": "query",
        "message": "Query cannot be empty"
      }
    ]
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z",
    "requestId": "req_123456789",
    "version": "v1"
  }
}
```

---

## API Gateway Specifications

### Gateway Configuration

The API Gateway serves as the single entry point for all client requests, handling:
- Request routing to appropriate microservices
- Authentication and authorization
- Rate limiting and throttling
- Request/response transformation
- Circuit breaking and retry logic

### Routing Rules

#### Service Routing Configuration
```yaml
routes:
  # Search Service Routes
  - id: search-service-v1
    uri: lb://search-service
    predicates:
      - Path=/api/v1/search/**
    filters:
      - RateLimit=1000/1m
      - CircuitBreaker=search-service
      - AddRequestHeader=X-Service-Name=search-service
      
  # AI Service Routes
  - id: ai-service-v1
    uri: lb://ai-service
    predicates:
      - Path=/api/v1/ai/**
    filters:
      - RateLimit=100/1m
      - CircuitBreaker=ai-service
      - Retry=3
      
  # User Management Routes
  - id: user-service-v1
    uri: lb://user-service
    predicates:
      - Path=/api/v1/auth/**,/api/v1/users/**
    filters:
      - RateLimit=500/1m
      - CircuitBreaker=user-service
```

### Rate Limiting Configuration

#### Tier-Based Rate Limits
```yaml
rateLimits:
  free:
    requestsPerMinute: 100
    requestsPerHour: 1000
    requestsPerDay: 5000
    
  premium:
    requestsPerMinute: 1000
    requestsPerHour: 10000
    requestsPerDay: 100000
    
  enterprise:
    requestsPerMinute: 5000
    requestsPerHour: 50000
    requestsPerDay: 1000000
```

### Circuit Breaker Configuration

#### Service-Specific Circuit Breakers
```yaml
circuitBreakers:
  search-service:
    failureRateThreshold: 50
    waitDurationInOpenState: 30s
    slidingWindowSize: 10
    
  ai-service:
    failureRateThreshold: 60
    waitDurationInOpenState: 60s
    slidingWindowSize: 20
    
  user-service:
    failureRateThreshold: 40
    waitDurationInOpenState: 20s
    slidingWindowSize: 15
```

---

## Core Service APIs

### Search Service API

#### Base URL: `/api/v1/search`

#### Endpoints

##### 1. Universal Search
```http
POST /api/v1/search
```

**Request Body:**
```json
{
  "query": "react hooks useEffect",
  "filters": {
    "technologies": ["react", "javascript"],
    "versions": ["18.0.0", "17.0.0"],
    "contentTypes": ["tutorial", "api-reference"],
    "difficultyLevels": ["beginner", "intermediate"],
    "languages": ["en"]
  },
  "pagination": {
    "page": 1,
    "pageSize": 20
  },
  "sorting": {
    "field": "relevance",
    "order": "desc"
  },
  "options": {
    "includeAIResults": true,
    "enableSemanticSearch": true,
    "contextWindow": 4000
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "results": [
      {
        "id": "result_123",
        "title": "Understanding useEffect Hook in React",
        "content": "The useEffect hook lets you perform side effects...",
        "contentType": "tutorial",
        "url": "https://example.com/react-useeffect",
        "technology": {
          "id": "tech_123",
          "name": "React",
          "version": "18.0.0"
        },
        "metadata": {
          "author": "John Doe",
          "publishDate": "2024-01-01",
          "readingTime": 5,
          "difficulty": "intermediate"
        },
        "relevanceScore": 0.95,
        "aiGenerated": false
      }
    ],
    "versionTabs": [
      {
        "version": "18.0.0",
        "count": 15,
        "isLatest": true
      },
      {
        "version": "17.0.0",
        "count": 8,
        "isLatest": false
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "totalItems": 150,
      "totalPages": 8,
      "hasNext": true,
      "hasPrev": false
    },
    "searchMeta": {
      "queryTime": 45,
      "totalResults": 150,
      "sources": ["official_docs", "community", "ai_generated"]
    }
  }
}
```

##### 2. Search Suggestions
```http
GET /api/v1/search/suggestions?q={query}&limit={limit}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "suggestions": [
      {
        "text": "useEffect hook",
        "type": "query",
        "frequency": 1250
      },
      {
        "text": "useState hook",
        "type": "related",
        "frequency": 980
      }
    ]
  }
}
```

##### 3. Popular Searches
```http
GET /api/v1/search/popular?technology={tech}&timeframe={timeframe}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "popularQueries": [
      {
        "query": "react hooks tutorial",
        "frequency": 5000,
        "trend": "up"
      }
    ]
  }
}
```

---

### Version Resolution Service API

#### Base URL: `/api/v1/versions`

#### Endpoints

##### 1. Get Available Versions
```http
GET /api/v1/versions/technologies/{technologyId}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "technology": {
      "id": "tech_123",
      "name": "React",
      "slug": "react"
    },
    "versions": [
      {
        "id": "ver_123",
        "version": "18.0.0",
        "semanticVersion": "18.0.0",
        "status": "active",
        "isLTS": false,
        "releaseDate": "2022-03-29",
        "eolDate": null,
        "compatibilityMatrix": {
          "node": ">=14.0.0",
          "typescript": ">=4.0.0"
        }
      }
    ]
  }
}
```

##### 2. Detect Version from Query
```http
POST /api/v1/versions/detect
```

**Request Body:**
```json
{
  "query": "react 17 hooks useEffect",
  "context": {
    "userPreferences": {
      "preferredVersions": {
        "react": "18.0.0"
      }
    }
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "detectedVersions": [
      {
        "technology": "react",
        "version": "17.0.0",
        "confidence": 0.9,
        "source": "explicit_mention"
      }
    ],
    "normalizedQuery": "react hooks useEffect",
    "suggestedVersions": [
      {
        "technology": "react",
        "version": "18.0.0",
        "reason": "latest_stable"
      }
    ]
  }
}
```

---

### Documentation Aggregation Service API

#### Base URL: `/api/v1/content`

#### Endpoints

##### 1. Get Content by ID
```http
GET /api/v1/content/{contentId}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "content_123",
    "title": "React Hooks Documentation",
    "content": "Full content here...",
    "contentType": "documentation",
    "source": {
      "id": "source_123",
      "name": "React Official Docs",
      "type": "official",
      "url": "https://react.dev"
    },
    "technology": {
      "id": "tech_123",
      "name": "React",
      "version": "18.0.0"
    },
    "metadata": {
      "author": "React Team",
      "lastUpdated": "2024-01-01",
      "qualityScore": 0.95,
      "readingTime": 10
    }
  }
}
```

##### 2. Trigger Content Refresh
```http
POST /api/v1/content/refresh
```

**Request Body:**
```json
{
  "sourceIds": ["source_123", "source_456"],
  "options": {
    "forceRefresh": false,
    "priority": "normal"
  }
}
```

---

### AI Orchestration Service API

#### Base URL: `/api/v1/ai`

#### Endpoints

##### 1. Generate AI Response
```http
POST /api/v1/ai/generate
```

**Request Body:**
```json
{
  "query": "How do I implement authentication in React?",
  "context": {
    "technology": "react",
    "version": "18.0.0",
    "userLevel": "intermediate"
  },
  "options": {
    "includeCodeExamples": true,
    "responseFormat": "detailed",
    "maxTokens": 1000
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "response": "To implement authentication in React...",
    "contextUsed": [
      {
        "contentId": "content_123",
        "title": "React Authentication Guide",
        "relevanceScore": 0.9
      }
    ],
    "metadata": {
      "llmProvider": "openai",
      "model": "gpt-4",
      "tokensUsed": 850,
      "responseTime": 1250,
      "cost": 0.025
    }
  }
}
```

##### 2. Get AI Response History
```http
GET /api/v1/ai/history?page={page}&pageSize={pageSize}
```

---

### Agent Service API

#### Base URL: `/api/v1/agents`

#### Endpoints

##### 1. Trigger Agent Task
```http
POST /api/v1/agents/tasks
```

**Request Body:**
```json
{
  "taskType": "content_curation",
  "parameters": {
    "technology": "react",
    "version": "18.0.0",
    "sources": ["official", "github"]
  },
  "priority": 5,
  "scheduledAt": "2024-01-01T00:00:00Z"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "taskId": "task_123",
    "status": "pending",
    "estimatedDuration": "30 minutes"
  }
}
```

##### 2. Get Task Status
```http
GET /api/v1/agents/tasks/{taskId}
```

---

### User Management Service API

#### Base URL: `/api/v1/auth` and `/api/v1/users`

#### Authentication Endpoints

##### 1. User Login
```http
POST /api/v1/auth/login
```

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "secure_password",
  "rememberMe": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "username": "johndoe",
      "firstName": "John",
      "lastName": "Doe",
      "roles": ["user"]
    },
    "tokens": {
      "accessToken": "jwt_access_token",
      "refreshToken": "jwt_refresh_token",
      "expiresIn": 3600
    }
  }
}
```

##### 2. User Registration
```http
POST /api/v1/auth/register
```

**Request Body:**
```json
{
  "email": "newuser@example.com",
  "username": "newuser",
  "password": "secure_password",
  "firstName": "New",
  "lastName": "User"
}
```

##### 3. Token Refresh
```http
POST /api/v1/auth/refresh
```

**Request Body:**
```json
{
  "refreshToken": "jwt_refresh_token"
}
```

#### User Profile Endpoints

##### 1. Get User Profile
```http
GET /api/v1/users/me
```

##### 2. Update User Profile
```http
PUT /api/v1/users/me
```

##### 3. Get User Preferences
```http
GET /api/v1/users/me/preferences
```

##### 4. Update User Preferences
```http
PUT /api/v1/users/me/preferences
```

---

### Analytics Service API

#### Base URL: `/api/v1/analytics`

#### Endpoints

##### 1. Track Usage Event
```http
POST /api/v1/analytics/events
```

**Request Body:**
```json
{
  "eventType": "search_performed",
  "resourceType": "search",
  "properties": {
    "query": "react hooks",
    "resultsCount": 25,
    "searchTime": 45
  }
}
```

##### 2. Get Usage Metrics
```http
GET /api/v1/analytics/metrics?timeframe={timeframe}&metric={metric}
```

##### 3. Get Search Analytics
```http
GET /api/v1/analytics/search?timeframe={timeframe}&groupBy={groupBy}
```

---

### Notification Service API

#### Base URL: `/api/v1/notifications`

#### Endpoints

##### 1. Get User Notifications
```http
GET /api/v1/notifications?page={page}&pageSize={pageSize}&status={status}
```

##### 2. Mark Notification as Read
```http
PUT /api/v1/notifications/{notificationId}/read
```

##### 3. Subscribe to Notifications
```http
POST /api/v1/notifications/subscriptions
```

---

### Collaboration Service API

#### Base URL: `/api/v1/collaboration`

#### Endpoints

##### 1. Create Bookmark
```http
POST /api/v1/collaboration/bookmarks
```

**Request Body:**
```json
{
  "contentId": "content_123",
  "title": "Useful React Hooks Guide",
  "tags": ["react", "hooks", "tutorial"],
  "notes": "Great reference for useEffect"
}
```

##### 2. Get User Bookmarks
```http
GET /api/v1/collaboration/bookmarks?page={page}&pageSize={pageSize}&tags={tags}
```

##### 3. Rate Content
```http
POST /api/v1/collaboration/ratings
```

**Request Body:**
```json
{
  "contentId": "content_123",
  "rating": 5,
  "comment": "Excellent explanation!"
}
```

##### 4. Add Comment
```http
POST /api/v1/collaboration/comments
```

**Request Body:**
```json
{
  "contentId": "content_123",
  "comment": "This helped me understand useEffect better",
  "parentCommentId": null
}
```

---

## Authentication and Authorization

### JWT Token Structure

#### Access Token Payload
```json
{
  "sub": "user_123",
  "email": "user@example.com",
  "roles": ["user", "premium"],
  "permissions": ["search:read", "ai:generate"],
  "tenantId": "tenant_123",
  "iat": 1640995200,
  "exp": 1640998800,
  "iss": "docverse-api",
  "aud": "docverse-client"
}
```

#### Refresh Token Payload
```json
{
  "sub": "user_123",
  "type": "refresh",
  "iat": 1640995200,
  "exp": 1643587200,
  "iss": "docverse-api",
  "aud": "docverse-client"
}
```

### Authorization Patterns

#### Role-Based Access Control (RBAC)
- **user**: Basic search and content access
- **premium**: Enhanced search, AI features, advanced analytics
- **admin**: Administrative functions, user management

#### Permission-Based Access Control
- `search:read`: Access to search functionality
- `ai:generate`: Generate AI responses
- `content:create`: Create custom content
- `analytics:read`: Access analytics data
- `admin:users`: Manage users

---

## Error Handling Standards

### Standard Error Codes

| Error Code | HTTP Status | Description |
|------------|-------------|-------------|
| VALIDATION_ERROR | 400 | Invalid request parameters |
| UNAUTHORIZED | 401 | Authentication required |
| FORBIDDEN | 403 | Insufficient permissions |
| NOT_FOUND | 404 | Resource not found |
| CONFLICT | 409 | Resource conflict |
| RATE_LIMITED | 429 | Rate limit exceeded |
| INTERNAL_ERROR | 500 | Internal server error |
| SERVICE_UNAVAILABLE | 503 | Service temporarily unavailable |

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input parameters",
    "details": [
      {
        "field": "query",
        "message": "Query cannot be empty",
        "code": "REQUIRED_FIELD"
      }
    ],
    "requestId": "req_123456789",
    "timestamp": "2024-01-01T00:00:00Z"
  },
  "meta": {
    "version": "v1",
    "requestId": "req_123456789"
  }
}
```

---

## Pagination, Filtering, and Sorting

### Pagination Pattern

#### Request Parameters
```http
GET /api/v1/search?page=1&pageSize=20&cursor=abc123
```

#### Response Format
```json
{
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 150,
    "totalPages": 8,
    "hasNext": true,
    "hasPrev": false,
    "nextCursor": "def456",
    "prevCursor": null
  }
}
```

### Filtering Pattern

#### Standard Filters
```http
GET /api/v1/search?filters[technologies]=react,javascript&filters[versions]=18.0.0&filters[contentTypes]=tutorial
```

#### Advanced Filters
```http
GET /api/v1/search?filters[dateRange][from]=2024-01-01&filters[dateRange][to]=2024-12-31&filters[qualityScore][min]=0.8
```

### Sorting Pattern

#### Basic Sorting
```http
GET /api/v1/search?sort=relevance&order=desc
```

#### Multi-field Sorting
```http
GET /api/v1/search?sort=relevance desc, publishDate desc
```

---

## Inter-Service Communication

### Synchronous Communication

#### gRPC Service Definitions
```protobuf
syntax = "proto3";

package docverse.search;

service SearchService {
  rpc Search(SearchRequest) returns (SearchResponse);
  rpc GetSuggestions(SuggestionsRequest) returns (SuggestionsResponse);
}

message SearchRequest {
  string query = 1;
  map<string, string> filters = 2;
  Pagination pagination = 3;
}

message SearchResponse {
  repeated SearchResult results = 1;
  Pagination pagination = 2;
  SearchMetadata metadata = 3;
}
```

### Asynchronous Communication

#### Kafka Event Schema
```json
{
  "eventId": "event_123",
  "eventType": "content_updated",
  "timestamp": "2024-01-01T00:00:00Z",
  "version": "1.0",
  "source": "documentation-service",
  "data": {
    "contentId": "content_123",
    "changeType": "UPDATE",
    "metadata": {
      "version": "2.0",
      "updatedBy": "agent_service"
    }
  }
}
```

---

## Webhook Specifications

### Webhook Configuration

#### Create Webhook
```http
POST /api/v1/webhooks
```

**Request Body:**
```json
{
  "url": "https://example.com/webhook",
  "events": ["content.updated", "user.created"],
  "secret": "webhook_secret",
  "active": true
}
```

#### Webhook Event Payload
```json
{
  "eventId": "event_123",
  "eventType": "content.updated",
  "timestamp": "2024-01-01T00:00:00Z",
  "data": {
    "contentId": "content_123",
    "changes": {
      "title": "New Title",
      "content": "Updated content"
    }
  },
  "signature": "sha256=signature_hash"
}
```

---

## Rate Limiting and Caching

### Rate Limiting Headers

```http
X-Rate-Limit-Limit: 1000
X-Rate-Limit-Remaining: 999
X-Rate-Limit-Reset: 1640995200
X-Rate-Limit-Retry-After: 60
```

### Caching Headers

```http
Cache-Control: public, max-age=300
ETag: "abc123"
Last-Modified: Wed, 01 Jan 2024 00:00:00 GMT
Vary: Accept-Encoding, Authorization
```

---

## OpenAPI Specifications

### Complete OpenAPI 3.0 Specification

```yaml
openapi: 3.0.3
info:
  title: DocVerse-AI API
  description: Enterprise Knowledge & Documentation Platform API
  version: 1.0.0
  contact:
    name: API Support
    email: api-support@docverse.ai
  license:
    name: MIT
    url: https://opensource.org/licenses/MIT

servers:
  - url: https://api.docverse.ai/v1
    description: Production server
  - url: https://staging-api.docverse.ai/v1
    description: Staging server

security:
  - BearerAuth: []

paths:
  /search:
    post:
      tags:
        - Search
      summary: Perform universal search
      description: Search across all documentation sources with AI-powered results
      operationId: search
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SearchRequest'
      responses:
        '200':
          description: Successful search response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SearchResponse'
        '400':
          $ref: '#/components/responses/BadRequest'
        '429':
          $ref: '#/components/responses/RateLimited'

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    SearchRequest:
      type: object
      required:
        - query
      properties:
        query:
          type: string
          minLength: 1
          maxLength: 1000
        filters:
          $ref: '#/components/schemas/SearchFilters'
        pagination:
          $ref: '#/components/schemas/Pagination'
        sorting:
          $ref: '#/components/schemas/Sorting'
        options:
          $ref: '#/components/schemas/SearchOptions'

    SearchResponse:
      type: object
      properties:
        success:
          type: boolean
        data:
          type: object
          properties:
            results:
              type: array
              items:
                $ref: '#/components/schemas/SearchResult'
            versionTabs:
              type: array
              items:
                $ref: '#/components/schemas/VersionTab'
            pagination:
              $ref: '#/components/schemas/PaginationInfo'
            searchMeta:
              $ref: '#/components/schemas/SearchMetadata'

    SearchResult:
      type: object
      properties:
        id:
          type: string
        title:
          type: string
        content:
          type: string
        contentType:
          type: string
          enum: [tutorial, api-reference, guide, example]
        url:
          type: string
        technology:
          $ref: '#/components/schemas/Technology'
        metadata:
          type: object
        relevanceScore:
          type: number
          minimum: 0
          maximum: 1
        aiGenerated:
          type: boolean

    Technology:
      type: object
      properties:
        id:
          type: string
        name:
          type: string
        version:
          type: string

    SearchFilters:
      type: object
      properties:
        technologies:
          type: array
          items:
            type: string
        versions:
          type: array
          items:
            type: string
        contentTypes:
          type: array
          items:
            type: string
        difficultyLevels:
          type: array
          items:
            type: string
            enum: [beginner, intermediate, advanced]
        languages:
          type: array
          items:
            type: string

    Pagination:
      type: object
      properties:
        page:
          type: integer
          minimum: 1
        pageSize:
          type: integer
          minimum: 1
          maximum: 100

    Sorting:
      type: object
      properties:
        field:
          type: string
          enum: [relevance, publishDate, qualityScore, popularity]
        order:
          type: string
          enum: [asc, desc]

    SearchOptions:
      type: object
      properties:
        includeAIResults:
          type: boolean
        enableSemanticSearch:
          type: boolean
        contextWindow:
          type: integer
          minimum: 1000
          maximum: 8000

    VersionTab:
      type: object
      properties:
        version:
          type: string
        count:
          type: integer
        isLatest:
          type: boolean

    PaginationInfo:
      type: object
      properties:
        page:
          type: integer
        pageSize:
          type: integer
        totalItems:
          type: integer
        totalPages:
          type: integer
        hasNext:
          type: boolean
        hasPrev:
          type: boolean

    SearchMetadata:
      type: object
      properties:
        queryTime:
          type: integer
        totalResults:
          type: integer
        sources:
          type: array
          items:
            type: string

    ErrorResponse:
      type: object
      properties:
        success:
          type: boolean
          example: false
        error:
          type: object
          properties:
            code:
              type: string
            message:
              type: string
            details:
              type: array
              items:
                type: object
            requestId:
              type: string
            timestamp:
              type: string
              format: date-time

  responses:
    BadRequest:
      description: Bad request - invalid parameters
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    
    Unauthorized:
      description: Unauthorized - authentication required
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    
    Forbidden:
      description: Forbidden - insufficient permissions
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    
    NotFound:
      description: Resource not found
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    
    RateLimited:
      description: Rate limit exceeded
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
    
    InternalError:
      description: Internal server error
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
```

---

## Conclusion

This comprehensive API specification provides a complete blueprint for implementing the DocVerse-AI platform's REST APIs. The design follows enterprise-grade standards with:

1. **Scalability**: Designed to handle millions of users with efficient pagination and caching
2. **Security**: Comprehensive authentication, authorization, and rate limiting
3. **Flexibility**: Versioned APIs supporting backward compatibility
4. **Performance**: Optimized for fast response times with intelligent caching
5. **Maintainability**: Clear structure and comprehensive documentation

The API design supports all core platform features while providing extensibility for future enhancements. Each service API is designed with clear boundaries and responsibilities, following microservices best practices.

The OpenAPI specifications can be used to generate client SDKs, API documentation, and testing frameworks, ensuring consistency across the entire platform.