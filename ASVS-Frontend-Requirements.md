# ASVS Frontend Implementation Requirements

## Requirements to Implement

| Req ID | Requirement Description | Status | Priority | Notes |
|--------|------------------------|--------|----------|-------|
| **V1.2.1** | Output encoding for HTTP response, HTML document, or XML document is relevant for context (HTML elements, attributes, comments, CSS, HTTP headers) | **Handled by Framework** | High | Design=TRUE. React/Next.js escapes HTML by default via JSX, no `dangerouslySetInnerHTML` found |
| **V1.2.2** | When dynamically building URLs, untrusted data is encoded according to context. Ensure only safe URL protocols permitted (disallow javascript:, data:) | **Partially Implemented** | High | Design=TRUE. Uses `encodeURIComponent` for search and file URLs, but needs URL protocol validation |
| **V1.2.3** | Output encoding/escaping when dynamically building JavaScript/JSON to avoid injection | **Handled by Framework** | High | Design=TRUE. Next.js/React handles JSON.stringify automatically |
| **V1.2.4** | Database queries use parameterized queries, ORMs, entity frameworks | **Handled by Backend** | Medium | Design=TRUE. Frontend has no direct database access |
| **V1.2.5** | Protection against OS command injection using parameterized OS queries | **Handled by Framework** | Medium | Design=TRUE. Frontend has no OS command execution |
| **V1.2.9** | Application escapes special characters in regular expressions | **Not Yet Implemented** | Medium | Design=TRUE. No user input in RegExp constructor found in src/ |
| **V1.3.2** | Avoid eval() or dynamic code execution (e.g., Spring EL). Sanitize user input if unavoidable | **Implemented** | High | Design=TRUE. No usage of `eval()` or `Function()` found in codebase |
| **V2.1.1** | Documentation defines input validation rules for data items | **Partially Implemented** | High | Design=TRUE. Has Zod schemas in `/lib/validations/` but lacks documentation |
| **V2.3.1** | Business logic flows process in expected sequential order without skipping steps | **Implemented** | High | Design=TRUE. Middleware validates flow (company registration → verification) |
| **V3.2.1** | Security controls prevent browsers from rendering content in incorrect context (Sec-Fetch-* headers, CSP sandbox, Content-Disposition) | **Not Yet Implemented** | High | Design=TRUE. No Sec-Fetch-* validation implemented |
| **V3.2.2** | Content as text uses safe rendering (createTextNode/textContent) instead of HTML rendering | **Handled by Framework** | High | Design=TRUE. React JSX renders text safely by default |
| **V3.3.1** | Cookies have 'Secure' attribute and '__Secure-' or '__Host-' prefix | **Partially Implemented** | High | Design=TRUE. NextAuth handles cookies but configuration needs verification |
| **V3.4.1** | HSTS header on all responses with at least 1 year max-age | **Not Yet Implemented** | High | Design=TRUE. Not configured in next.config.ts |
| **V3.4.2** | CORS Access-Control-Allow-Origin validated against allowlist | **Handled by Backend** | High | Design=TRUE. CORS should be managed at backend API |
| **V3.5.1** | CSRF protection using anti-forgery tokens or validation that requests originate from application | **Partially Implemented** | Critical | Design=TRUE. NextAuth has CSRF protection for auth, but other API endpoints lack it |
| **V3.5.3** | Sensitive functionality uses appropriate HTTP methods (POST/PUT/PATCH/DELETE, not GET) | **Implemented** | High | Design=TRUE. Verified usage of POST/PUT/DELETE for state-changing operations |
| **V3.5.5** | postMessage interface validates origin and message syntax | **Not Applicable** | Medium | Design=TRUE. No `postMessage` usage found in codebase |
| **V3.7.2** | Auto-redirect to different hostname only if destination on allowlist | **Partially Implemented** | Medium | Design=TRUE. OAuth redirect to Google (hardcoded URL) - needs validation |
| **V4.1.1** | Every HTTP response has Content-Type header matching actual content with charset | **Handled by Framework** | Medium | Design=TRUE. Next.js sets Content-Type automatically |
| **V4.1.2** | Only user-facing endpoints redirect HTTP to HTTPS; services/APIs don't auto-redirect | **Handled by Infrastructure** | Medium | Design=TRUE. Managed by hosting/reverse proxy |
| **V4.2.1** | Components determine HTTP message boundaries correctly to prevent request smuggling | **Handled by Framework** | Medium | Design=TRUE. Node.js HTTP parser handles this |
| **V4.2.2** | Content-Length header doesn't conflict with actual content length | **Handled by Framework** | Low | Design=TRUE. Fetch API handles automatically |
| **V5.1.1** | Documentation defines permitted file types, extensions, max size, and safety handling | **Partially Implemented** | High | Design=TRUE. Has validation logic in file-validation.ts but lacks documentation |
| **V5.2.1** | Only accept files of processable size (performance/DoS prevention) | **Implemented** | High | Design=TRUE. Has maxSize validation (10MB for PDF, 5MB for images) |
| **V5.2.2** | Validate file extension matches content type and magic bytes | **Partially Implemented** | High | Design=TRUE. Validates file type and extension but lacks magic bytes validation |
| **V5.2.4** | File size quota and max files per user enforced | **Not Yet Implemented** | Medium | Design=TRUE. No per-user quota tracking implemented |

## Important Requirements (Design=FALSE but Critical for Frontend)

| Req ID | Requirement Description | Status | Priority | Notes |
|--------|------------------------|--------|----------|-------|
| **V2.2.1** | Input validated against business/functional expectations using allowlist or predefined rules | **Implemented** | Critical | Has comprehensive Zod schemas validation (cpsk, company, job-post, application) |
| **V2.2.2** | Input validation enforced at trusted service layer (not relying on client-side) | **Implemented** | Critical | API client has validation and backend must also validate |
| **V2.4.1** | Anti-automation controls against excessive calls (rate limiting) | **Not Yet Implemented** | High | Should implement rate limiting middleware or backend rate limit |
| **V3.3.2** | Cookie SameSite attribute set appropriately for CSRF protection | **Implemented** | High | Verified in test files using `sameSite: 'Lax'` |
| **V3.3.4** | Sensitive cookies (session tokens) have HttpOnly attribute | **Handled by NextAuth** | High | NextAuth configures session cookies as HttpOnly by default |
| **V3.4.3** | Content-Security-Policy with object-src 'none', base-uri 'none', and allowlist/nonces | **Not Yet Implemented** | High | No CSP headers configured |
| **V3.4.4** | X-Content-Type-Options: nosniff on all responses | **Not Yet Implemented** | High | Not in security headers |
| **V3.4.5** | Referrer-Policy to prevent data leakage via Referer header | **Not Yet Implemented** | Medium | Not in security headers |
| **V3.4.6** | CSP frame-ancestors directive to prevent clickjacking | **Not Yet Implemented** | High | No CSP configuration |
| **V3.5.2** | If using CORS preflight for CSRF, ensure all sensitive calls trigger preflight | **Handled by Backend** | High | CORS preflight managed at backend |

## Summary

### ✅ Already Implemented / Handled by Framework:
1. **HTML Output Encoding** - React/Next.js escapes by default
2. **URL Encoding** - Uses `encodeURIComponent` for query parameters
3. **JSON Encoding** - JavaScript JSON.stringify handles it
4. **No eval()** - No dynamic code execution found
5. **HTTP Methods** - Correctly uses POST/PUT/DELETE
6. **File Size Validation** - Has maxSize checks (10MB PDF, 5MB images)
7. **Input Validation** - Has comprehensive Zod schemas
8. **Business Logic Flow** - Middleware controls registration/verification flow
9. **SameSite Cookies** - Configured as 'Lax'
10. **Content-Type Headers** - Next.js handles automatically

### ⚠️ Partially Implemented (Needs Improvement):
1. **URL Protocol Validation** - Need to add checks for `javascript:` and `data:` URLs
2. **Cookie Security** - Need to verify complete NextAuth config (Secure, __Host- prefix)
3. **File Validation** - Need to add magic bytes validation
4. **CSRF Protection** - NextAuth provides it for auth, but other API endpoints should have it

### ❌ Not Yet Implemented (Action Required):
1. **Security Headers** - Need to add in next.config.ts:
   - Strict-Transport-Security (HSTS)
   - Content-Security-Policy (CSP)
   - X-Content-Type-Options: nosniff
   - Referrer-Policy
2. **Rate Limiting** - Anti-automation controls
3. **File Upload Quota** - Per-user file quota tracking
4. **Documentation** - Input validation rules and file handling policies
5. **Sec-Fetch Headers Validation** - For contextual security

### 📝 Not Applicable to Frontend:
- Database parameterized queries (handled by backend)
- OS command injection (no shell access)
- CORS configuration (handled by backend API)
- HTTP message structure (handled by Node.js/Next.js)