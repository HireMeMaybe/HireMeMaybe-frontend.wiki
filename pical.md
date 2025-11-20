# ASVS Frontend Implementation Requirements (ฉบับตรวจสอบแล้ว)

## Requirements to Implement

| Req ID | Requirement Description | Status | Priority | Notes |
|--------|------------------------|--------|----------|-------|
| **V1.2.1** | Output encoding for HTTP response, HTML document, or XML document is relevant for context (HTML elements, attributes, comments, CSS, HTTP headers) | **Handled by Framework** | High | React/Next.js escape HTML โดย default ผ่าน JSX, ไม่พบการใช้ `dangerouslySetInnerHTML` |
| **V1.2.2** | When dynamically building URLs, untrusted data is encoded according to context. Ensure only safe URL protocols permitted (disallow javascript:, data:) | **Partially Implemented** | High | Design=TRUE. ใช้ `encodeURIComponent` ใน search และ file URL แล้ว แต่ต้องตรวจสอบ URL protocol validation |
| **V1.2.3** | Output encoding/escaping when dynamically building JavaScript/JSON to avoid injection | **Handled by Framework** | High | Design=TRUE. Next.js/React จัดการ JSON.stringify อัตโนมัติ |
| **V1.2.4** | Database queries use parameterized queries, ORMs, entity frameworks | **Handled by Backend** | Medium | Design=TRUE. Frontend ไม่มี direct database access |
| **V1.2.5** | Protection against OS command injection using parameterized OS queries | **Handled by Framework** | Medium | Design=TRUE. Frontend ไม่มี OS command execution |
| **V1.2.9** | Application escapes special characters in regular expressions | **Not Yet Implemented** | Medium | Design=TRUE. ไม่พบการใช้ user input ใน RegExp constructor ใน src/ |
| **V1.3.2** | Avoid eval() or dynamic code execution (e.g., Spring EL). Sanitize user input if unavoidable | **Implemented** | High | Design=TRUE. ไม่พบการใช้ `eval()` หรือ `Function()` ใน codebase |
| **V2.1.1** | Documentation defines input validation rules for data items | **Partially Implemented** | High | Design=TRUE. มี Zod schemas ใน `/lib/validations/` แต่ขาด documentation |
| **V2.3.1** | Business logic flows process in expected sequential order without skipping steps | **Implemented** | High | Design=TRUE. Middleware ตรวจสอบ flow (company registration → verification) |
| **V3.2.1** | Security controls prevent browsers from rendering content in incorrect context (Sec-Fetch-* headers, CSP sandbox, Content-Disposition) | **Not Yet Implemented** | High | Design=TRUE. ยังไม่มี Sec-Fetch-* validation |
| **V3.2.2** | Content as text uses safe rendering (createTextNode/textContent) instead of HTML rendering | **Handled by Framework** | High | Design=TRUE. React JSX render text safely โดย default |
| **V3.3.1** | Cookies have 'Secure' attribute and '__Secure-' or '__Host-' prefix | **Partially Implemented** | High | Design=TRUE. NextAuth จัดการ cookies แต่ต้องตรวจสอบ configuration |
| **V3.4.1** | HSTS header on all responses with at least 1 year max-age | **Not Yet Implemented** | High | Design=TRUE. ยังไม่มีใน next.config.ts |
| **V3.4.2** | CORS Access-Control-Allow-Origin validated against allowlist | **Handled by Backend** | High | Design=TRUE. CORS ควรจัดการที่ backend API |
| **V3.5.1** | CSRF protection using anti-forgery tokens or validation that requests originate from application | **Partially Implemented** | Critical | Design=TRUE. NextAuth มี CSRF protection สำหรับ auth, แต่ API endpoints อื่นยังไม่มี |
| **V3.5.3** | Sensitive functionality uses appropriate HTTP methods (POST/PUT/PATCH/DELETE, not GET) | **Implemented** | High | Design=TRUE. ตรวจสอบแล้วใช้ POST/PUT/DELETE สำหรับ state-changing operations |
| **V3.5.5** | postMessage interface validates origin and message syntax | **Not Applicable** | Medium | Design=TRUE. ไม่พบการใช้ `postMessage` ใน codebase |
| **V3.7.2** | Auto-redirect to different hostname only if destination on allowlist | **Partially Implemented** | Medium | Design=TRUE. OAuth redirect ไป Google (hardcoded URL) - ควรเพิ่ม validation |
| **V4.1.1** | Every HTTP response has Content-Type header matching actual content with charset | **Handled by Framework** | Medium | Design=TRUE. Next.js ตั้ง Content-Type อัตโนมัติ |
| **V4.1.2** | Only user-facing endpoints redirect HTTP to HTTPS; services/APIs don't auto-redirect | **Handled by Infrastructure** | Medium | Design=TRUE. จัดการโดย hosting/reverse proxy |
| **V4.2.1** | Components determine HTTP message boundaries correctly to prevent request smuggling | **Handled by Framework** | Medium | Design=TRUE. Node.js HTTP parser จัดการให้ |
| **V4.2.2** | Content-Length header doesn't conflict with actual content length | **Handled by Framework** | Low | Design=TRUE. Fetch API จัดการอัตโนมัติ |
| **V5.1.1** | Documentation defines permitted file types, extensions, max size, and safety handling | **Partially Implemented** | High | Design=TRUE. มี validation logic ใน file-validation.ts แต่ขาด documentation |
| **V5.2.1** | Only accept files of processable size (performance/DoS prevention) | **Implemented** | High | Design=TRUE. มี maxSize validation (10MB สำหรับ PDF, 5MB สำหรับ images) |
| **V5.2.2** | Validate file extension matches content type and magic bytes | **Partially Implemented** | High | Design=TRUE. ตรวจสอบ file type และ extension แล้ว แต่ยังไม่มี magic bytes validation |
| **V5.2.4** | File size quota and max files per user enforced | **Not Yet Implemented** | Medium | Design=TRUE. ยังไม่มี per-user quota tracking |

## Important Requirements (Design=FALSE but Critical for Frontend)

| Req ID | Requirement Description | Status | Priority | Notes |
|--------|------------------------|--------|----------|-------|
| **V2.2.1** | Input validated against business/functional expectations using allowlist or predefined rules | **Implemented** | Critical | มี Zod schemas validation ครบถ้วน (cpsk, company, job-post, application) |
| **V2.2.2** | Input validation enforced at trusted service layer (not relying on client-side) | **Implemented** | Critical | API client มี validation และ backend ต้องมี validation เช่นกัน |
| **V2.4.1** | Anti-automation controls against excessive calls (rate limiting) | **Not Yet Implemented** | High | ควรใช้ rate limiting middleware หรือ backend rate limit |
| **V3.3.2** | Cookie SameSite attribute set appropriately for CSRF protection | **Implemented** | High | ตรวจสอบใน test files มีการใช้ `sameSite: 'Lax'` |
| **V3.3.4** | Sensitive cookies (session tokens) have HttpOnly attribute | **Handled by NextAuth** | High | NextAuth configuration ตั้งค่า session cookies เป็น HttpOnly โดย default |
| **V3.4.3** | Content-Security-Policy with object-src 'none', base-uri 'none', and allowlist/nonces | **Not Yet Implemented** | High | ยังไม่มี CSP headers |
| **V3.4.4** | X-Content-Type-Options: nosniff on all responses | **Not Yet Implemented** | High | ยังไม่มีใน security headers |
| **V3.4.5** | Referrer-Policy to prevent data leakage via Referer header | **Not Yet Implemented** | Medium | ยังไม่มีใน security headers |
| **V3.4.6** | CSP frame-ancestors directive to prevent clickjacking | **Not Yet Implemented** | High | ยังไม่มี CSP configuration |
| **V3.5.2** | If using CORS preflight for CSRF, ensure all sensitive calls trigger preflight | **Handled by Backend** | High | CORS preflight จัดการที่ backend |

## Summary

### ✅ Already Implemented / Handled by Framework:
1. **HTML Output Encoding** - React/Next.js escape โดย default
2. **URL Encoding** - ใช้ `encodeURIComponent` สำหรับ query parameters
3. **JSON Encoding** - JavaScript JSON.stringify จัดการให้
4. **No eval()** - ไม่พบการใช้ dynamic code execution
5. **HTTP Methods** - ใช้ POST/PUT/DELETE ถูกต้องแล้ว
6. **File Size Validation** - มี maxSize checks (10MB PDF, 5MB images)
7. **Input Validation** - มี Zod schemas ครบถ้วน
8. **Business Logic Flow** - Middleware ควบคุม registration/verification flow
9. **SameSite Cookies** - ตั้งค่าเป็น 'Lax' แล้ว
10. **Content-Type Headers** - Next.js จัดการอัตโนมัติ

### ⚠️ Partially Implemented (ต้องปรับปรุง):
1. **URL Protocol Validation** - ต้องเพิ่มการตรวจสอบ `javascript:` และ `data:` URLs
2. **Cookie Security** - ต้องตรวจสอบ NextAuth config ให้ครบ (Secure, __Host- prefix)
3. **File Validation** - ต้องเพิ่ม magic bytes validation
4. **CSRF Protection** - NextAuth มีให้ auth แล้ว แต่ API endpoints อื่นควรมี

### ❌ Not Yet Implemented (ต้องทำ):
1. **Security Headers** - ต้องเพิ่มใน next.config.ts:
   - Strict-Transport-Security (HSTS)
   - Content-Security-Policy (CSP)
   - X-Content-Type-Options: nosniff
   - Referrer-Policy
2. **Rate Limiting** - Anti-automation controls
3. **File Upload Quota** - Per-user file quota tracking
4. **Documentation** - Input validation rules และ file handling policies
5. **Sec-Fetch Headers Validation** - สำหรับ contextual security

### 📝 Not Applicable to Frontend:
- Database parameterized queries (handled by backend)
- OS command injection (no shell access)
- CORS configuration (handled by backend API)
- HTTP message structure (handled by Node.js/Next.js)