---
marp: true
theme: custom-tech
paginate: true
header: 'Product Documentation - Technical Writer: 24ds2000137@ds.study.iitm.ac.in'
footer: 'Software Company Documentation | Page'
style: |
  /* Custom Theme Specification */
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');
  
  section {
    font-family: 'Inter', sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: #333;
    font-size: 28px;
    padding: 60px;
  }
  
  /* Header styling */
  header {
    background: rgba(255, 255, 255, 0.95);
    color: #333;
    font-size: 16px;
    font-weight: 600;
    padding: 10px 20px;
    border-radius: 0 0 10px 10px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  }
  
  /* Footer styling */
  footer {
    background: rgba(255, 255, 255, 0.95);
    color: #333;
    font-size: 14px;
    padding: 8px 20px;
    border-radius: 10px 10px 0 0;
    box-shadow: 0 -2px 10px rgba(0,0,0,0.1);
  }
  
  /* Title slide styling */
  section.title {
    background: linear-gradient(45deg, #1e3c72, #2a5298);
    color: white;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
  
  section.title h1 {
    font-size: 3.5em;
    margin-bottom: 0.3em;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
  }
  
  section.title h2 {
    font-size: 1.8em;
    font-weight: 300;
    margin-bottom: 1em;
    opacity: 0.9;
  }
  
  /* Code blocks */
  pre {
    background: #2d3748;
    color: #e2e8f0;
    border-radius: 12px;
    padding: 20px;
    font-size: 0.8em;
    box-shadow: 0 4px 15px rgba(0,0,0,0.2);
  }
  
  code {
    background: #4a5568;
    color: #e2e8f0;
    padding: 4px 8px;
    border-radius: 4px;
    font-family: 'Fira Code', monospace;
  }
  
  /* Mathematical equations */
  .math {
    background: rgba(255, 255, 255, 0.95);
    padding: 20px;
    border-radius: 10px;
    margin: 20px 0;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    text-align: center;
    font-size: 1.2em;
  }
  
  /* Custom boxes */
  .info-box {
    background: rgba(59, 130, 246, 0.1);
    border-left: 5px solid #3b82f6;
    padding: 20px;
    margin: 20px 0;
    border-radius: 0 10px 10px 0;
  }
  
  .warning-box {
    background: rgba(245, 158, 11, 0.1);
    border-left: 5px solid #f59e0b;
    padding: 20px;
    margin: 20px 0;
    border-radius: 0 10px 10px 0;
  }
  
  .success-box {
    background: rgba(34, 197, 94, 0.1);
    border-left: 5px solid #22c55e;
    padding: 20px;
    margin: 20px 0;
    border-radius: 0 10px 10px 0;
  }
  
  /* Email highlight */
  .email-highlight {
    background: linear-gradient(45deg, #ff6b6b, #feca57);
    color: white;
    padding: 15px 25px;
    border-radius: 25px;
    font-weight: 600;
    display: inline-block;
    margin: 10px 0;
    box-shadow: 0 4px 15px rgba(0,0,0,0.2);
  }
  
  /* Background image styling */
  section.bg-image {
    background-size: cover;
    background-position: center;
    color: white;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.7);
  }
  
  section.bg-image::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0,0,0,0.4);
    z-index: -1;
  }
  
  /* Lists styling */
  ul, ol {
    line-height: 1.6;
  }
  
  li {
    margin: 10px 0;
  }
  
  /* Tables */
  table {
    border-collapse: collapse;
    width: 100%;
    margin: 20px 0;
    background: white;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  }
  
  th, td {
    padding: 15px;
    text-align: left;
    border-bottom: 1px solid #e5e7eb;
  }
  
  th {
    background: #f8fafc;
    font-weight: 600;
    color: #374151;
  }
---

<!-- _class: title -->

# Product Documentation
## API Reference & Developer Guide

### Technical Writer
<div class="email-highlight">📧 24ds2000137@ds.study.iitm.ac.in</div>

**Software Company**  
*Version 2.1.0 | December 2024*

---

<!-- _class: bg-image -->
<!-- _backgroundImage: url('https://images.unsplash.com/photo-1518709268805-4e9042af2176?ixlib=rb-4.0.3&auto=format&fit=crop&w=2000&q=80') -->

# API Overview
## Powerful, Scalable, Developer-Friendly

- **RESTful Architecture** - Industry standard design
- **Real-time WebSocket Support** - Live data streaming
- **Comprehensive SDKs** - Multiple language support
- **Enterprise Security** - OAuth 2.0 & JWT tokens

<div class="email-highlight">Contact: 24ds2000137@ds.study.iitm.ac.in</div>

---

# Getting Started

<div class="info-box">
<strong>📋 Prerequisites</strong><br>
• Node.js 16+ or Python 3.8+<br>
• API Key (register at developer portal)<br>
• Basic understanding of REST APIs
</div>

## Quick Installation

```bash
# npm installation
npm install @company/api-sdk

# Python installation
pip install company-api-sdk

# Direct REST API
curl -H "Authorization: Bearer YOUR_TOKEN" \
     https://api.company.com/v2/status
```

**Support Contact:** 24ds2000137@ds.study.iitm.ac.in

---

# Authentication & Security

## API Key Authentication

```javascript
// JavaScript SDK
import { CompanyAPI } from '@company/api-sdk';

const api = new CompanyAPI({
  apiKey: 'your-api-key-here',
  environment: 'production' // or 'sandbox'
});

// Making authenticated requests
const response = await api.users.getProfile();
```

<div class="warning-box">
<strong>⚠️ Security Best Practices</strong><br>
• Never expose API keys in client-side code<br>
• Use environment variables for sensitive data<br>
• Implement proper rate limiting<br>
• Rotate keys regularly
</div>

---

# Rate Limiting & Performance

## Algorithmic Complexity Analysis

<div class="math">

**Search Algorithm Complexity:**
$$O(log\ n)$$ for binary search operations

**Batch Processing:**
$$O(n \cdot log\ n)$$ for sorted batch operations

**Real-time Updates:**
$$O(1)$$ amortized time for WebSocket events

</div>

| Operation Type | Rate Limit | Complexity |
|----------------|------------|------------|
| GET Requests | 1000/hour | O(1) |
| POST/PUT | 500/hour | O(log n) |
| Batch Operations | 100/hour | O(n log n) |
| WebSocket | 10 connections | O(1) |

---

# Data Models & Schemas

## User Object Structure

```json
{
  "id": "usr_1234567890",
  "email": "user@example.com",
  "profile": {
    "firstName": "John",
    "lastName": "Doe",
    "avatar": "https://cdn.company.com/avatars/123.jpg"
  },
  "permissions": ["read", "write", "admin"],
  "createdAt": "2024-12-05T09:44:00Z",
  "lastActive": "2024-12-05T09:44:00Z"
}
```

<div class="success-box">
<strong>✅ Validation Rules</strong><br>
• Email must be valid format<br>
• ID follows pattern: usr_[10 digits]<br>
• Timestamps in ISO 8601 format
</div>

---

# WebSocket Real-time Events

## Connection & Event Handling

```python
# Python WebSocket client
import websocket
import json

def on_message(ws, message):
    data = json.loads(message)
    print(f"Received: {data['event']} - {data['payload']}")

def on_error(ws, error):
    print(f"WebSocket error: {error}")

# Connect to real-time API
ws = websocket.WebSocketApp(
    "wss://api.company.com/v2/realtime",
    header=["Authorization: Bearer YOUR_TOKEN"],
    on_message=on_message,
    on_error=on_error
)

ws.run_forever()
```

**Real-time Support:** 24ds2000137@ds.study.iitm.ac.in

---

# Error Handling & Debugging

## HTTP Status Codes & Responses

| Status Code | Meaning | Action Required |
|-------------|---------|-----------------|
| 200 | Success | Continue processing |
| 400 | Bad Request | Check request format |
| 401 | Unauthorized | Verify API key |
| 429 | Rate Limited | Implement backoff |
| 500 | Server Error | Contact support |

```javascript
// Error handling example
try {
  const response = await api.data.fetch(params);
  return response.data;
} catch (error) {
  if (error.status === 429) {
    // Implement exponential backoff
    await sleep(Math.pow(2, retryCount) * 1000);
    return retryRequest();
  }
  throw new APIError(error.message, error.status);
}
```

---

# SDK Examples & Use Cases

## Common Integration Patterns

<div class="info-box">
<strong>🔧 Popular Use Cases</strong><br>
• User authentication & management<br>
• Real-time data synchronization<br>
• Batch data processing<br>
• Analytics & reporting
</div>

```typescript
// TypeScript SDK with full type safety
interface APIResponse<T> {
  data: T;
  meta: {
    page: number;
    totalPages: number;
    totalItems: number;
  };
}

class UserService {
  async getUsers(page = 1): Promise<APIResponse<User[]>> {
    return await this.api.get(`/users?page=${page}`);
  }
  
  async createUser(userData: CreateUserRequest): Promise<User> {
    return await this.api.post('/users', userData);
  }
}
```

---

# Performance Optimization

## Caching & Best Practices

### Time Complexity for Common Operations

<div class="math">

**Cache Hit Ratio Optimization:**
$$Hit\ Ratio = \frac{Cache\ Hits}{Total\ Requests} \times 100\%$$

**Response Time Calculation:**
$$Response\ Time = Network\ Latency + Processing\ Time + Queue\ Time$$

**Optimal Batch Size:**
$$Batch\ Size = \sqrt{2 \times Setup\ Cost \times Request\ Rate}$$

</div>

```python
# Caching implementation
from functools import lru_cache
import asyncio

class APIClient:
    @lru_cache(maxsize=128)
    def get_user_cached(self, user_id: str):
        """Cache user data for 5 minutes"""
        return self._fetch_user(user_id)
    
    async def batch_process(self, items: list, batch_size: int = 50):
        """Process items in optimal batches"""
        for i in range(0, len(items), batch_size):
            batch = items[i:i + batch_size]
            await self._process_batch(batch)
```

---

# Monitoring & Analytics

## API Usage Metrics

| Metric | Current | Target | Status |
|--------|---------|--------|--------|
| Uptime | 99.95% | 99.9% | ✅ Excellent |
| Avg Response | 120ms | <200ms | ✅ Good |
| Error Rate | 0.05% | <0.1% | ✅ Excellent |
| Throughput | 10K req/min | 8K req/min | ✅ Above Target |

<div class="success-box">
<strong>📊 Monitoring Dashboard</strong><br>
• Real-time performance metrics<br>
• Custom alerting rules<br>
• Historical trend analysis<br>
• SLA compliance tracking
</div>

**Analytics Support:** 24ds2000137@ds.study.iitm.ac.in

---

# Migration Guide

## Upgrading from v1.x to v2.x

### Breaking Changes & Solutions

```diff
// Old v1.x syntax
- const user = await api.getUser(123);
+ const user = await api.users.getById('usr_1234567890');

// Authentication changes
- api.setToken('simple-token');
+ api.configure({ 
+   apiKey: 'your-api-key',
+   environment: 'production'
+ });

// Response format changes
- response.result
+ response.data
```

<div class="warning-box">
<strong>🚨 Migration Timeline</strong><br>
• v1.x deprecated: March 2025<br>
• v1.x end-of-life: June 2025<br>
• Migration support available until EOL
</div>

---

# Support & Resources

## Getting Help

<div class="info-box">
<strong>📚 Documentation Resources</strong><br>
• Interactive API Explorer<br>
• Code examples repository<br>
• Video tutorials & webinars<br>
• Community forum & Discord
</div>

### Contact Information

- **Technical Writer:** <span class="email-highlight">24ds2000137@ds.study.iitm.ac.in</span>
- **Developer Support:** support@company.com
- **Emergency Hotline:** +1-800-DEV-HELP
- **Documentation Issues:** docs@company.com

### Response Times
- **Critical Issues:** < 2 hours
- **General Support:** < 24 hours
- **Feature Requests:** 3-5 business days

---

<!-- _class: title -->

# Thank You!

## Questions & Discussion

### 📧 Contact
<div class="email-highlight">24ds2000137@ds.study.iitm.ac.in</div>

### 🔗 Resources
- **Documentation:** docs.company.com
- **API Explorer:** api.company.com/explorer
- **GitHub:** github.com/company/api-sdk
- **Community:** community.company.com

*Happy coding! 🚀*
