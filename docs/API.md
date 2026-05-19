# API Documentation

## Base URL

- **Local:** `http://localhost:8000`
- **AWS:** `http://<load-balancer-ip>:8000`

## Services

### API Gateway (Port 8000)
Acts as the single entry point for all microservices.

```bash
# Health check
GET /health

# Response:
{
  "status": "ok",
  "timestamp": "2024-05-13T10:30:00Z",
  "services": {
    "auth": "healthy",
    "user": "healthy",
    "product": "healthy",
    "order": "healthy"
  }
}
```

---

## Authentication Service (Port 8001)

### Register User
```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securepassword",
  "name": "John Doe"
}

# Response (201 Created):
{
  "id": "user-123",
  "email": "user@example.com",
  "name": "John Doe",
  "token": "eyJhbGciOiJIUzI1NiIs..."
}
```

### Login
```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securepassword"
}

# Response (200 OK):
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "expiresIn": 3600
}
```

### Verify Token
```http
POST /auth/verify
Content-Type: application/json
Authorization: Bearer <token>

# Response (200 OK):
{
  "valid": true,
  "userId": "user-123",
  "expiresIn": 3500
}
```

### Logout
```http
POST /auth/logout
Authorization: Bearer <token>

# Response (200 OK):
{
  "success": true
}
```

---

## User Service (Port 8002)

### Get User Profile
```http
GET /users/{userId}
Authorization: Bearer <token>

# Response (200 OK):
{
  "id": "user-123",
  "email": "user@example.com",
  "name": "John Doe",
  "created_at": "2024-05-01T00:00:00Z",
  "updated_at": "2024-05-10T00:00:00Z"
}
```

### Update User Profile
```http
PUT /users/{userId}
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com"
}

# Response (200 OK):
{
  "id": "user-123",
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

### List All Users (Admin)
```http
GET /users?page=1&limit=20
Authorization: Bearer <admin-token>

# Response (200 OK):
{
  "users": [
    {
      "id": "user-123",
      "email": "user@example.com",
      "name": "John Doe"
    }
  ],
  "total": 100,
  "page": 1,
  "limit": 20
}
```

---

## Product Service (Port 8004)

### List Products
```http
GET /products?page=1&limit=20&category=electronics
Authorization: Bearer <token>

# Response (200 OK):
{
  "products": [
    {
      "id": "prod-123",
      "name": "Laptop",
      "description": "High-performance laptop",
      "price": 999.99,
      "category": "electronics",
      "stock": 50,
      "image_url": "https://images.example.com/laptop.jpg"
    }
  ],
  "total": 500,
  "page": 1,
  "limit": 20
}
```

### Get Product Details
```http
GET /products/{productId}
Authorization: Bearer <token>

# Response (200 OK):
{
  "id": "prod-123",
  "name": "Laptop",
  "description": "High-performance laptop",
  "price": 999.99,
  "category": "electronics",
  "stock": 50,
  "image_url": "https://images.example.com/laptop.jpg",
  "created_at": "2024-01-01T00:00:00Z"
}
```

### Search Products
```http
GET /products/search?q=laptop
Authorization: Bearer <token>

# Response (200 OK):
{
  "results": [
    {
      "id": "prod-123",
      "name": "Laptop",
      "price": 999.99,
      "relevance": 0.95
    }
  ],
  "count": 1
}
```

### Create Product (Admin)
```http
POST /products
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "name": "Tablet",
  "description": "Portable tablet",
  "price": 499.99,
  "category": "electronics",
  "stock": 100
}

# Response (201 Created):
{
  "id": "prod-456",
  "name": "Tablet",
  "price": 499.99
}
```

### Update Product (Admin)
```http
PUT /products/{productId}
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "stock": 75
}

# Response (200 OK):
{
  "id": "prod-123",
  "stock": 75
}
```

---

## Order Service (Port 8003)

### Create Order
```http
POST /orders
Authorization: Bearer <token>
Content-Type: application/json

{
  "items": [
    {
      "product_id": "prod-123",
      "quantity": 1,
      "price": 999.99
    }
  ],
  "shipping_address": {
    "street": "123 Main St",
    "city": "Anytown",
    "state": "CA",
    "zip": "12345"
  }
}

# Response (201 Created):
{
  "id": "order-789",
  "user_id": "user-123",
  "total": 999.99,
  "status": "pending",
  "created_at": "2024-05-13T10:30:00Z"
}
```

### Get Order Details
```http
GET /orders/{orderId}
Authorization: Bearer <token>

# Response (200 OK):
{
  "id": "order-789",
  "user_id": "user-123",
  "items": [
    {
      "product_id": "prod-123",
      "product_name": "Laptop",
      "quantity": 1,
      "price": 999.99
    }
  ],
  "total": 999.99,
  "status": "shipped",
  "shipping_address": {...},
  "created_at": "2024-05-13T10:30:00Z",
  "updated_at": "2024-05-14T05:00:00Z"
}
```

### List User Orders
```http
GET /users/{userId}/orders?status=shipped
Authorization: Bearer <token>

# Response (200 OK):
{
  "orders": [
    {
      "id": "order-789",
      "total": 999.99,
      "status": "shipped",
      "created_at": "2024-05-13T10:30:00Z"
    }
  ],
  "count": 1
}
```

### Update Order Status (Admin)
```http
PATCH /orders/{orderId}/status
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "status": "shipped",
  "tracking_number": "123456789"
}

# Response (200 OK):
{
  "id": "order-789",
  "status": "shipped",
  "tracking_number": "123456789"
}
```

### Cancel Order
```http
POST /orders/{orderId}/cancel
Authorization: Bearer <token>

# Response (200 OK):
{
  "id": "order-789",
  "status": "cancelled",
  "refund_amount": 999.99
}
```

---

## Error Responses

### 400 Bad Request
```json
{
  "error": "Bad Request",
  "message": "Invalid request payload",
  "details": {
    "email": "Email is required"
  }
}
```

### 401 Unauthorized
```json
{
  "error": "Unauthorized",
  "message": "Token is missing or invalid"
}
```

### 403 Forbidden
```json
{
  "error": "Forbidden",
  "message": "You don't have permission to access this resource"
}
```

### 404 Not Found
```json
{
  "error": "Not Found",
  "message": "Product with id prod-123 not found"
}
```

### 500 Internal Server Error
```json
{
  "error": "Internal Server Error",
  "message": "An unexpected error occurred",
  "requestId": "abc-123-def"
}
```

---

## Rate Limiting

API endpoints are rate-limited to prevent abuse:

- **Unauthenticated requests:** 100 requests/hour
- **Authenticated requests:** 1000 requests/hour
- **Admin requests:** 5000 requests/hour

**Rate limit headers:**
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1684075800
```

When limit exceeded (429 Too Many Requests):
```json
{
  "error": "Too Many Requests",
  "message": "Rate limit exceeded",
  "retryAfter": 3600
}
```

---

## Authentication

All endpoints except login/register require authentication via Bearer token:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

### Token Format
JWT token containing:
- User ID
- User email
- Expiration time
- Permissions/roles

### Token Expiration
- Tokens expire after 1 hour
- Use refresh endpoint to get new token
- Logout invalidates token immediately

---

## Response Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK - Request successful |
| 201 | Created - Resource created |
| 204 | No Content - Successful but no response body |
| 400 | Bad Request - Invalid input |
| 401 | Unauthorized - Authentication required |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource doesn't exist |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Server Error - Internal error |
| 503 | Service Unavailable - Maintenance |

---

## Testing

### Using cURL
```bash
# Register user
curl -X POST http://localhost:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"pass","name":"Test"}'

# Get products
curl -X GET http://localhost:8000/products \
  -H "Authorization: Bearer <token>"

# Create order
curl -X POST http://localhost:8000/orders \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"items":[{"product_id":"prod-123","quantity":1}]}'
```

### Using Postman
1. Import collection from `/docs/postman-collection.json`
2. Set environment variables (base_url, token)
3. Run requests

### Using Thunder Client (VS Code)
1. Open Thunder Client extension
2. Import collection
3. Execute requests

---

## Webhooks

Services emit webhooks for important events:

### Order Placed
```
POST https://your-domain.com/webhooks/order-placed
Content-Type: application/json

{
  "event": "order.created",
  "order_id": "order-789",
  "user_id": "user-123",
  "total": 999.99,
  "timestamp": "2024-05-13T10:30:00Z"
}
```

### Payment Received
```
POST https://your-domain.com/webhooks/payment-received
Content-Type: application/json

{
  "event": "payment.received",
  "order_id": "order-789",
  "amount": 999.99,
  "timestamp": "2024-05-13T10:35:00Z"
}
```

---

## Pagination

Endpoints returning lists support pagination:

```http
GET /products?page=1&limit=20&sort=price&order=asc
```

**Query Parameters:**
- `page` - Page number (default: 1)
- `limit` - Items per page (default: 20, max: 100)
- `sort` - Sort field (e.g., price, created_at)
- `order` - Sort order (asc or desc)

**Response:**
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 500,
    "pages": 25
  }
}
```

---

## Filtering

Endpoints support filtering:

```http
GET /products?category=electronics&price_min=100&price_max=1000&in_stock=true
GET /orders?status=shipped&created_after=2024-05-01&created_before=2024-05-13
```

---

## Monitoring

Use Kira AI assistant to monitor API health:

```bash
# Ask Kira
python app.py

# Then ask: "What's the API response time?"
# Or: "Show me errors from the last hour"
```

---

## Support

For API issues:
1. Check [ARCHITECTURE.md](ARCHITECTURE.md) for system design
2. Review logs: `kubectl logs <pod-name>`
3. Check Prometheus: http://localhost:9090
4. Create GitHub issue with details
