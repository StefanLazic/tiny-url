# Tiny URL — Functional Specification

## 1. Overview

Tiny URL is a URL shortening service that converts long URLs into short, easy-to-share links. When users click on a short URL, they are redirected to the original (long) URL.

### Goals

- Provide a simple API to shorten URLs
- Redirect short URLs to their original destinations with minimal latency
- Handle high read throughput (redirects are far more frequent than writes)
- Ensure short URLs are unique and non-guessable

---

## 2. Functional Requirements

### 2.1 Shorten URL

- **Input:** A valid long URL
- **Output:** A short URL (e.g., `https://tiny.url/abc123`)
- The system generates a unique short code for each long URL
- Optionally, users may provide a custom alias for the short URL
- Optionally, users may set an expiration time for the short URL

### 2.2 Redirect

- When a user visits a short URL, the system looks up the corresponding long URL and responds with an HTTP 301 (Moved Permanently) or 302 (Found) redirect
- If the short URL does not exist or has expired, return HTTP 404

### 2.3 URL Info (Optional)

- Retrieve metadata about a short URL: original URL, creation date, expiration, click count

---

## 3. API Design

### 3.1 Create Short URL

```
POST /api/urls
```

**Request Body:**

```json
{
  "url": "https://www.example.com/very/long/path?query=param",
  "custom_alias": "my-link",       // optional
  "expires_at": "2026-12-31T23:59:59Z"  // optional
}
```

**Response (201 Created):**

```json
{
  "short_url": "https://tiny.url/abc123",
  "short_code": "abc123",
  "url": "https://www.example.com/very/long/path?query=param",
  "created_at": "2026-05-24T21:00:00Z",
  "expires_at": "2026-12-31T23:59:59Z"
}
```

**Error Responses:**

| Status | Condition |
|--------|-----------|
| 400 | Invalid URL format |
| 409 | Custom alias already in use |

### 3.2 Redirect

```
GET /{short_code}
```

**Response:**

- `301 Moved Permanently` with `Location` header set to the original URL
- `404 Not Found` if the short code does not exist or has expired

### 3.3 Get URL Info

```
GET /api/urls/{short_code}
```

**Response (200 OK):**

```json
{
  "short_code": "abc123",
  "url": "https://www.example.com/very/long/path?query=param",
  "created_at": "2026-05-24T21:00:00Z",
  "expires_at": "2026-12-31T23:59:59Z",
  "click_count": 42
}
```

### 3.4 Delete Short URL

```
DELETE /api/urls/{short_code}
```

**Response:** `204 No Content`

---

## 4. Data Model

### URLs Table

| Field | Type | Description |
|-------|------|-------------|
| id | BIGINT (PK) | Auto-increment primary key |
| short_code | VARCHAR(10) | Unique short code (indexed) |
| original_url | TEXT | The original long URL |
| created_at | TIMESTAMP | Creation time |
| expires_at | TIMESTAMP | Expiration time (nullable) |
| click_count | BIGINT | Number of times the short URL was accessed |

### Indexes

- Unique index on `short_code` (used for fast lookups during redirect)

---

## 5. URL Shortening Algorithm

### Approach: Base62 Encoding

1. Generate a unique ID (auto-increment or distributed ID generator)
2. Encode the ID using Base62 (characters: `a-z`, `A-Z`, `0-9`)
3. This produces a short, URL-safe string

**Example:**
- ID `123456789` → Base62 → `8m0Kx`

### Short Code Length

- 6 characters → ~56 billion unique codes (62^6)
- 7 characters → ~3.5 trillion unique codes (62^7)
- Start with 6 characters; extend if needed

### Custom Aliases

- Validate custom aliases (alphanumeric + hyphens, 3–30 characters)
- Check for uniqueness before saving

---

## 6. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Read latency (redirect) | < 50ms (p99) |
| Write latency (create) | < 200ms (p99) |
| Availability | 99.9% uptime |
| Read:Write ratio | ~100:1 |
| Max URL length | 2048 characters |
| Short code length | 6–7 characters |

### Scalability Considerations

- **Caching:** Use an in-memory cache (e.g., Redis) for hot short codes to reduce database load
- **Database:** A relational database (e.g., PostgreSQL) for persistence
- **Horizontal scaling:** Stateless application servers behind a load balancer

---

## 7. Edge Cases & Validation

| Scenario | Handling |
|----------|----------|
| Invalid URL format | Return 400 with error message |
| Duplicate long URL submitted | Generate a new short code (each submission gets its own link) |
| Custom alias already taken | Return 409 Conflict |
| Expired short URL accessed | Return 404 Not Found |
| Short code not found | Return 404 Not Found |
| URL exceeds max length | Return 400 with error message |
| Malicious URL submitted | Optionally validate against blocklists |

---

## 8. Future Enhancements

- User accounts and authentication
- Rate limiting per user/IP
- Analytics dashboard (clicks over time, geographic data, referrers)
- QR code generation for short URLs
- Bulk URL shortening via API
