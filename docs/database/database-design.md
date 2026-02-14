# DocVerse-AI Database Schema Design

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Database Architecture Overview](#database-architecture-overview)
3. [PostgreSQL Schema Design](#postgresql-schema-design)
   - [Public/Shared Data Schema](#publicshared-data-schema)
   - [User Management Schema](#user-management-schema)
   - [Analytics Schema](#analytics-schema)
   - [AI Content Schema](#ai-content-schema)
   - [Agent Workflows Schema](#agent-workflows-schema)
   - [Tenant-Specific Schema](#tenant-specific-schema)
4. [Entity-Relationship Diagrams](#entity-relationship-diagrams)
5. [Indexing Strategy](#indexing-strategy)
6. [Vector Database Schema](#vector-database-schema)
7. [Redis Cache Structure](#redis-cache-structure)
8. [Data Migration Strategy](#data-migration-strategy)
9. [Security & Privacy Considerations](#security--privacy-considerations)
10. [SQL DDL Statements](#sql-ddl-statements)

---

## Executive Summary

This document provides a comprehensive database schema design for the DocVerse-AI enterprise Knowledge & Documentation Platform. The design supports:

- Multi-tenant architecture with hybrid data isolation
- Scalable storage for millions of users and documents
- Version-aware technology documentation
- AI-powered search and RAG implementation
- Analytics and usage tracking
- Autonomous content curation

The database architecture uses:
- **PostgreSQL 15+** as the primary relational database
- **Vector Database** (provider-agnostic) for semantic search
- **Redis** for caching and session management

---

## Database Architecture Overview

### Multi-Tenancy Strategy

We implement a **hybrid multi-tenancy approach**:
- **Shared Database**: Public data (technologies, versions, documentation)
- **Tenant-Specific Schemas**: User data, preferences, custom content

```
┌─────────────────────────────────────────────────────────┐
│                    PostgreSQL Cluster                   │
├─────────────────────────────────────────────────────────┤
│  Public Schema (shared)                                │
│  ├── technologies                                      │
│  ├── versions                                          │
│  ├── documentation                                     │
│  └── content_sources                                   │
├─────────────────────────────────────────────────────────┤
│  Tenant Schema Template                                │
│  ├── tenant_users                                      │
│  ├── user_preferences                                 │
│  ├── search_history                                    │
│  ├── bookmarks                                         │
│  └── custom_content                                    │
├─────────────────────────────────────────────────────────┤
│  Analytics Schema (shared)                             │
│  ├── usage_metrics                                     │
│  ├── search_analytics                                  │
│  └── performance_metrics                               │
├─────────────────────────────────────────────────────────┤
│  AI Schema (shared)                                    │
│  ├── ai_prompts                                        │
│  ├── ai_responses                                      │
│  ├── embeddings                                         │
│  └── rag_contexts                                      │
└─────────────────────────────────────────────────────────┘
```

---

## PostgreSQL Schema Design

### Public/Shared Data Schema

#### Technologies Table

Stores information about different technologies, frameworks, and tools.

```sql
CREATE TABLE technologies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    category VARCHAR(100) NOT NULL,
    description TEXT,
    website_url VARCHAR(500),
    repository_url VARCHAR(500),
    logo_url VARCHAR(500),
    tags JSONB DEFAULT '[]',
    popularity_score DECIMAL(5,2) DEFAULT 0.0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID REFERENCES users(id),
    updated_by UUID REFERENCES users(id)
);

-- Indexes for performance
CREATE INDEX idx_technologies_name ON technologies(name);
CREATE INDEX idx_technologies_slug ON technologies(slug);
CREATE INDEX idx_technologies_category ON technologies(category);
CREATE INDEX idx_technologies_tags ON technologies USING GIN(tags);
CREATE INDEX idx_technologies_popularity ON technologies(popularity_score DESC);
```

#### Versions Table

Manages version information for technologies with semantic versioning support.

```sql
CREATE TABLE versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    technology_id UUID NOT NULL REFERENCES technologies(id) ON DELETE CASCADE,
    version_string VARCHAR(50) NOT NULL,
    semantic_version SEMVER NOT NULL,
    release_date DATE,
    status VARCHAR(20) DEFAULT 'active' CHECK (status IN ('active', 'deprecated', 'beta', 'alpha')),
    is_lts BOOLEAN DEFAULT false,
    eol_date DATE,
    release_notes TEXT,
    download_url VARCHAR(500),
    documentation_url VARCHAR(500),
    compatibility_matrix JSONB DEFAULT '{}',
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(technology_id, version_string)
);

-- Indexes for performance
CREATE INDEX idx_versions_technology ON versions(technology_id);
CREATE INDEX idx_versions_semver ON versions(semantic_version);
CREATE INDEX idx_versions_status ON versions(status);
CREATE INDEX idx_versions_release_date ON versions(release_date DESC);
CREATE INDEX idx_versions_lts ON versions(is_lts) WHERE is_lts = true;
```

#### Documentation Sources Table

Stores information about various documentation sources.

```sql
CREATE TABLE documentation_sources (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    source_type VARCHAR(50) NOT NULL CHECK (source_type IN ('official', 'github', 'blog', 'api', 'stackoverflow', 'custom')),
    base_url VARCHAR(500) NOT NULL,
    technology_id UUID REFERENCES technologies(id),
    version_id UUID REFERENCES versions(id),
    authentication_config JSONB DEFAULT '{}',
    fetch_config JSONB DEFAULT '{}',
    quality_score DECIMAL(5,2) DEFAULT 0.0,
    last_fetched_at TIMESTAMP WITH TIME ZONE,
    fetch_frequency_hours INTEGER DEFAULT 24,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_doc_sources_type ON documentation_sources(source_type);
CREATE INDEX idx_doc_sources_technology ON documentation_sources(technology_id);
CREATE INDEX idx_doc_sources_version ON documentation_sources(version_id);
CREATE INDEX idx_doc_sources_quality ON documentation_sources(quality_score DESC);
CREATE INDEX idx_doc_sources_active ON documentation_sources(is_active) WHERE is_active = true;
```

#### Content Items Table

Stores individual documentation content items.

```sql
CREATE TABLE content_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id UUID NOT NULL REFERENCES documentation_sources(id) ON DELETE CASCADE,
    title VARCHAR(500) NOT NULL,
    content TEXT NOT NULL,
    content_type VARCHAR(50) DEFAULT 'text' CHECK (content_type IN ('text', 'markdown', 'html', 'code')),
    url VARCHAR(1000),
    hash VARCHAR(64) UNIQUE NOT NULL, -- SHA-256 hash for deduplication
    language VARCHAR(10),
    content_length INTEGER,
    reading_time_minutes INTEGER,
    difficulty_level VARCHAR(20) CHECK (difficulty_level IN ('beginner', 'intermediate', 'advanced')),
    tags JSONB DEFAULT '[]',
    metadata JSONB DEFAULT '{}',
    quality_score DECIMAL(5,2) DEFAULT 0.0,
    last_verified_at TIMESTAMP WITH TIME ZONE,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_content_source ON content_items(source_id);
CREATE INDEX idx_content_hash ON content_items(hash);
CREATE INDEX idx_content_type ON content_items(content_type);
CREATE INDEX idx_content_language ON content_items(language);
CREATE INDEX idx_content_difficulty ON content_items(difficulty_level);
CREATE INDEX idx_content_tags ON content_items USING GIN(tags);
CREATE INDEX idx_content_quality ON content_items(quality_score DESC);
CREATE INDEX idx_content_active ON content_items(is_active) WHERE is_active = true;
CREATE INDEX idx_content_search ON content_items USING GIN(to_tsvector('english', title || ' ' || content));
```

---

## User Management Schema

### Users Table

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    avatar_url VARCHAR(500),
    timezone VARCHAR(50) DEFAULT 'UTC',
    language VARCHAR(10) DEFAULT 'en',
    email_verified BOOLEAN DEFAULT false,
    email_verification_token VARCHAR(255),
    password_reset_token VARCHAR(255),
    password_reset_expires TIMESTAMP WITH TIME ZONE,
    last_login_at TIMESTAMP WITH TIME ZONE,
    is_active BOOLEAN DEFAULT true,
    is_locked BOOLEAN DEFAULT false,
    failed_login_attempts INTEGER DEFAULT 0,
    locked_until TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    last_activity_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_users_tenant ON users(tenant_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_active ON users(is_active) WHERE is_active = true;
CREATE INDEX idx_users_last_activity ON users(last_activity_at DESC);
```

### Roles Table

```sql
CREATE TABLE roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    permissions JSONB DEFAULT '[]',
    is_system_role BOOLEAN DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(tenant_id, name)
);

-- Indexes
CREATE INDEX idx_roles_tenant ON roles(tenant_id);
CREATE INDEX idx_roles_system ON roles(is_system_role) WHERE is_system_role = true;
```

### User Roles Table

```sql
CREATE TABLE user_roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    assigned_by UUID REFERENCES users(id),
    assigned_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP WITH TIME ZONE,
    
    UNIQUE(user_id, role_id)
);

-- Indexes
CREATE INDEX idx_user_roles_user ON user_roles(user_id);
CREATE INDEX idx_user_roles_role ON user_roles(role_id);
```

### User Preferences Table

```sql
CREATE TABLE user_preferences (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    preference_key VARCHAR(100) NOT NULL,
    preference_value JSONB NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(user_id, preference_key)
);

-- Indexes
CREATE INDEX idx_user_preferences_user ON user_preferences(user_id);
CREATE INDEX idx_user_preferences_key ON user_preferences(preference_key);
```

---

## Analytics Schema

### Usage Metrics Table

```sql
CREATE TABLE usage_metrics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID,
    user_id UUID REFERENCES users(id),
    event_type VARCHAR(50) NOT NULL,
    resource_type VARCHAR(50),
    resource_id UUID,
    properties JSONB DEFAULT '{}',
    ip_address INET,
    user_agent TEXT,
    session_id VARCHAR(255),
    timestamp TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Partitioning by month for performance
CREATE TABLE usage_metrics_y2024m01 PARTITION OF usage_metrics
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

-- Indexes
CREATE INDEX idx_usage_metrics_tenant ON usage_metrics(tenant_id);
CREATE INDEX idx_usage_metrics_user ON usage_metrics(user_id);
CREATE INDEX idx_usage_metrics_event ON usage_metrics(event_type);
CREATE INDEX idx_usage_metrics_timestamp ON usage_metrics(timestamp DESC);
CREATE INDEX idx_usage_metrics_resource ON usage_metrics(resource_type, resource_id);
```

### Search Analytics Table

```sql
CREATE TABLE search_analytics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID,
    user_id UUID REFERENCES users(id),
    query TEXT NOT NULL,
    query_hash VARCHAR(64) NOT NULL,
    results_count INTEGER,
    clicked_result_id UUID,
    click_position INTEGER,
    search_duration_ms INTEGER,
    filters_applied JSONB DEFAULT '{}',
    timestamp TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_search_analytics_tenant ON search_analytics(tenant_id);
CREATE INDEX idx_search_analytics_user ON search_analytics(user_id);
CREATE INDEX idx_search_analytics_query_hash ON search_analytics(query_hash);
CREATE INDEX idx_search_analytics_timestamp ON search_analytics(timestamp DESC);
```

---

## AI Content Schema

### AI Prompts Table

```sql
CREATE TABLE ai_prompts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    prompt_template TEXT NOT NULL,
    prompt_type VARCHAR(50) NOT NULL CHECK (prompt_type IN ('search', 'rag', 'summarization', 'explanation', 'custom')),
    variables JSONB DEFAULT '{}',
    llm_provider VARCHAR(50),
    model_name VARCHAR(100),
    temperature DECIMAL(3,2) DEFAULT 0.7,
    max_tokens INTEGER,
    is_active BOOLEAN DEFAULT true,
    version INTEGER DEFAULT 1,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID REFERENCES users(id)
);

-- Indexes
CREATE INDEX idx_ai_prompts_type ON ai_prompts(prompt_type);
CREATE INDEX idx_ai_prompts_active ON ai_prompts(is_active) WHERE is_active = true;
CREATE INDEX idx_ai_prompts_provider ON ai_prompts(llm_provider);
```

### AI Responses Table

```sql
CREATE TABLE ai_responses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prompt_id UUID REFERENCES ai_prompts(id),
    tenant_id UUID,
    user_id UUID REFERENCES users(id),
    original_query TEXT NOT NULL,
    processed_query TEXT,
    context_used JSONB DEFAULT '[]',
    response TEXT NOT NULL,
    response_hash VARCHAR(64) UNIQUE NOT NULL,
    llm_provider VARCHAR(50),
    model_name VARCHAR(100),
    tokens_used INTEGER,
    cost_usd DECIMAL(10,6),
    response_time_ms INTEGER,
    quality_score DECIMAL(5,2),
    user_feedback INTEGER CHECK (user_feedback >= 1 AND user_feedback <= 5),
    feedback_comment TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_ai_responses_tenant ON ai_responses(tenant_id);
CREATE INDEX idx_ai_responses_user ON ai_responses(user_id);
CREATE INDEX idx_ai_responses_prompt ON ai_responses(prompt_id);
CREATE INDEX idx_ai_responses_hash ON ai_responses(response_hash);
CREATE INDEX idx_ai_responses_provider ON ai_responses(llm_provider);
CREATE INDEX idx_ai_responses_timestamp ON ai_responses(created_at DESC);
```

---

## Agent Workflows Schema

### Agent Tasks Table

```sql
CREATE TABLE agent_tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_type VARCHAR(50) NOT NULL CHECK (task_type IN ('content_curation', 'quality_check', 'version_detection', 'content_update')),
    status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'running', 'completed', 'failed', 'cancelled')),
    priority INTEGER DEFAULT 5 CHECK (priority >= 1 AND priority <= 10),
    parameters JSONB DEFAULT '{}',
    result JSONB,
    error_message TEXT,
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,
    scheduled_at TIMESTAMP WITH TIME ZONE,
    started_at TIMESTAMP WITH TIME ZONE,
    completed_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_agent_tasks_type ON agent_tasks(task_type);
CREATE INDEX idx_agent_tasks_status ON agent_tasks(status);
CREATE INDEX idx_agent_tasks_priority ON agent_tasks(priority DESC);
CREATE INDEX idx_agent_tasks_scheduled ON agent_tasks(scheduled_at) WHERE status = 'pending';
```

---

## Entity-Relationship Diagrams

### Public Data ERD

```
technologies (1) ---------> (N) versions
    |                           |
    |                           |
    |                           |
    |                   (1) -----> (N) documentation_sources
    |                                   |
    |                                   |
    |                                   |
    |                           (1) -----> (N) content_items
```

### User Management ERD

```
users (1) ---------> (N) user_roles
    |                   |
    |                   |
    |              (N) -----> (1) roles
    |
    |
    |
    |---------> (1) user_preferences (N)
```

---

## Indexing Strategy

### Primary Indexes
- All primary keys use UUID with B-tree indexes
- Foreign keys have appropriate indexes for join performance

### Secondary Indexes
- **Search Optimization**: GIN indexes on text search vectors
- **JSON Data**: GIN indexes on JSONB fields for query performance
- **Time Series**: BRIN indexes on timestamp columns for large tables
- **Partial Indexes**: For frequently filtered boolean columns

### Composite Indexes
- `(tenant_id, user_id)` for multi-tenant queries
- `(technology_id, version_string)` for version lookups
- `(timestamp, tenant_id)` for analytics queries

---

## Vector Database Schema

### Document Embeddings Structure

```json
{
  "id": "unique_vector_id",
  "content_id": "reference_to_content_item",
  "tenant_id": "tenant_identifier",
  "technology_id": "technology_reference",
  "version_id": "version_reference",
  "embedding": [0.1, 0.2, 0.3, ...],
  "embedding_model": "text-embedding-ada-002",
  "embedding_dimension": 1536,
  "content_type": "documentation",
  "metadata": {
    "title": "Document Title",
    "url": "https://example.com/doc",
    "language": "en",
    "last_updated": "2024-01-01T00:00:00Z"
  },
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-01-01T00:00:00Z"
}
```

### Metadata for Semantic Search

```json
{
  "search_filters": {
    "technologies": ["react", "javascript"],
    "versions": ["18.0.0", "17.0.0"],
    "content_types": ["tutorial", "api-reference"],
    "difficulty_levels": ["beginner", "intermediate"],
    "languages": ["en"]
  },
  "ranking_signals": {
    "quality_score": 0.85,
    "recency_score": 0.7,
    "popularity_score": 0.9,
    "relevance_score": 0.95
  }
}
```

---

## Redis Cache Structure

### Cache Keys and TTL Strategies

```
# Search Results Cache
search:results:{query_hash} -> TTL: 30 minutes
search:results:{query_hash}:{page} -> TTL: 30 minutes

# User Session Cache
session:{session_id} -> TTL: 24 hours
user:preferences:{user_id} -> TTL: 1 hour

# Content Cache
content:item:{content_id} -> TTL: 1 hour
content:version:{version_id} -> TTL: 6 hours

# AI Response Cache
ai:response:{response_hash} -> TTL: 24 hours
ai:embedding:{content_hash} -> TTL: 7 days

# Analytics Cache
analytics:popular:{tenant_id} -> TTL: 1 hour
analytics:trending:{time_period} -> TTL: 30 minutes

# Rate Limiting
rate_limit:{user_id}:{endpoint} -> TTL: 1 minute
rate_limit:{ip_address}:{endpoint} -> TTL: 1 minute
```

### Hot Content Caching Patterns

```
# Technology Information
tech:info:{tech_slug} -> TTL: 6 hours
tech:versions:{tech_id} -> TTL: 6 hours
tech:latest:{tech_id} -> TTL: 1 hour

# Documentation Content
doc:content:{content_hash} -> TTL: 2 hours
doc:metadata:{content_id} -> TTL: 6 hours

# Search Suggestions
search:suggestions:{prefix} -> TTL: 1 hour
search:popular:{tenant_id} -> TTL: 30 minutes
```

---

## Data Migration Strategy

### Schema Versioning

```sql
CREATE TABLE schema_migrations (
    version VARCHAR(255) PRIMARY KEY,
    applied_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    checksum VARCHAR(64),
    execution_time_ms INTEGER
);
```

### Migration Scripts Approach

1. **Version-controlled migrations** using Flyway or Liquibase
2. **Rollback scripts** for each migration
3. **Test data migrations** in staging environments
4. **Blue-green deployments** for zero-downtime migrations

### Backward Compatibility

1. **Feature flags** for new schema features
2. **View-based compatibility** for API consumers
3. **Gradual column deprecation** with notice periods
4. **Data transformation layers** for format changes

---

## Security & Privacy Considerations

### GDPR Compliance

1. **Data Minimization**: Store only necessary user data
2. **Right to Erasure**: Implement soft delete with cleanup jobs
3. **Data Portability**: Export functionality for user data
4. **Consent Management**: Track user consent for data processing

### Data Encryption

```sql
-- Column-level encryption for sensitive data
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Encrypted email storage example
ALTER TABLE users ADD COLUMN email_encrypted BYTEA;
UPDATE users SET email_encrypted = pgp_sym_encrypt(email, current_setting('app.encryption_key'));
```

### Row-Level Security

```sql
-- Enable RLS for tenant isolation
ALTER TABLE user_preferences ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON user_preferences
    FOR ALL TO application_user
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

### Audit Trail

```sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    table_name VARCHAR(255) NOT NULL,
    operation VARCHAR(10) NOT NULL CHECK (operation IN ('INSERT', 'UPDATE', 'DELETE')),
    record_id UUID NOT NULL,
    old_values JSONB,
    new_values JSONB,
    user_id UUID REFERENCES users(id),
    timestamp TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    ip_address INET
);
```

---

## SQL DDL Statements

### Complete Schema Creation Script

```sql
-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";

-- Create schemas
CREATE SCHEMA IF NOT EXISTS public;
CREATE SCHEMA IF NOT EXISTS analytics;
CREATE SCHEMA IF NOT EXISTS ai;
CREATE SCHEMA IF NOT EXISTS agents;

-- Set default privileges
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO application_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON SEQUENCES TO application_user;

-- Create custom types
CREATE TYPE user_status AS ENUM ('active', 'inactive', 'suspended');
CREATE TYPE content_type AS ENUM ('text', 'markdown', 'html', 'code');
CREATE TYPE task_status AS ENUM ('pending', 'running', 'completed', 'failed', 'cancelled');

-- Create indexes for performance optimization
-- (Indexes are included in table definitions above)

-- Create triggers for automatic timestamp updates
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ language 'plpgsql';

-- Apply triggers to relevant tables
CREATE TRIGGER update_technologies_updated_at BEFORE UPDATE ON technologies
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Create views for commonly accessed data
CREATE VIEW technology_summary AS
SELECT 
    t.id,
    t.name,
    t.slug,
    t.category,
    t.description,
    COUNT(v.id) as version_count,
    MAX(v.release_date) as latest_release,
    t.popularity_score
FROM technologies t
LEFT JOIN versions v ON t.id = v.technology_id
WHERE t.is_active = true
GROUP BY t.id, t.name, t.slug, t.category, t.description, t.popularity_score;
```

---

## Conclusion

This comprehensive database schema design provides a robust foundation for the DocVerse-AI platform, addressing:

1. **Scalability**: Optimized for millions of users and documents
2. **Performance**: Strategic indexing and caching strategies
3. **Multi-tenancy**: Hybrid approach balancing isolation and efficiency
4. **AI Integration**: Structured storage for prompts, responses, and embeddings
5. **Analytics**: Comprehensive tracking of usage and performance
6. **Security**: GDPR compliance and data protection measures
7. **Maintainability**: Clear migration strategy and versioning

The schema supports the platform's core features while providing flexibility for future enhancements and scaling requirements.