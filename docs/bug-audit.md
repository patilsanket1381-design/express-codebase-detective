
# Express.js Bug Audit Report

## Review Summary

- Repository: expressjs/express
- Version: 5.3.0
- Commit: 43fca52
- Critical Issues: 0
- High Issues: 0
- Medium Issues: 2
- Low Issues: 10
- Code Quality Issues: 2

## Medium Severity Findings

### 1. Typed Array Handling in res.send()
- File: lib/response.js
- Lines: 151-154, 167-178, 218
- Issue: Typed arrays other than Uint8Array may be incorrectly converted.
- Suggested Fix: Convert typed arrays using their underlying buffer and byte length.
- Verification: CONFIRMED – Reproduced using Float32Array and Uint16Array on Node v22.23.5 with Express 5.3.0.

### 2. View Path and Module Loading in res.render()
- File: lib/view.js
- Lines: 77-87, 114-119
- Issue: View names may resolve outside the configured views directory.
- Suggested Fix: Validate resolved paths and restrict view engine loading.
-- **Verification:** CONFIRMED – Reproduced using a temporary directory, an outside template file, and Express 5.3.0 on Node v22.23.5. Confirmed that `res.render()` can resolve and render a template outside the configured `views` directory when an untrusted view name is supplied.

## Low Severity Findings

1. app.listen() may retain an error listener after startup.
2. Render options may override settings and cache.
3. Extended query parser allows prototype-named keys.
4. Unknown Content-Type values may become false.
5. JSONP callback sanitization may produce an empty callback.
6. req.query is re-parsed on every access.
7. res.redirect() has edge cases with invalid arguments.
8. res.send() has unsupported value handling issues.
9. res.sendFile() may throw on malformed Unicode.
10. res.links() does not escape its values.

## Code Quality Issues

1. Switch case variable declaration should use braces.
2. Variable naming in acceptParams() can be improved.

## Verification Status

## Verification Status

- Medium Finding 1 (Typed Array Handling): CONFIRMED through manual reproduction.
- Medium Finding 2 (View Path Resolution): CONFIRMED through manual reproduction.
- Remaining Low Severity Findings: NOT YET VERIFIED.
- Code Quality Issues: NOT YET VERIFIED.

Only manually reproduced findings are marked as confirmed. The remaining findings require further investigation before being considered genuine issues.
