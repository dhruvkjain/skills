---
name: comments
description: Common format and guidelines for docstrings, comments and markdown files documentation generation.
---

## When to Use
- user mentions "document this" or "add comments" or "add docstring" 
- generating code that needs documentation
- writing API or module documentation
- creating README or architectural docs

## Guidelines
- document public APIs; keep internal implementation comments minimal
- explain "why", not "what"; the code shows what it does
- one-liner should be a complete sentence describing the primary purpose
- for complex algorithms, add reference papers, specs, or external docs
- keep comments and docstrings in sync with code; stale or not revised docs are worse than none
- don't document obvious code; `let x = x + 1` doesn't need a comment
- avoid "magic number" comments; use named constants instead
- parameter documentation: type, constraints, and side effects
- error/exception documentation: what conditions trigger each error and when to handle them
- for performance-sensitive code: document time/space complexity and any assumptions
- markdown docs: use clear hierarchy, code blocks with language tags, links to code

## Example Format

### Rust
```rust
/// One-line summary of what this function does.
///
/// Longer explanation if needed - describe the algorithm, coordinate system,
/// units, or any non-obvious behavior. Keep it factual, not conversational.
///
/// # Arguments
///
/// * `src` - Input image. Must be RGB with `u8` pixels.
/// * `dst` - Pre-allocated output image. Must match `src` dimensions.
///
/// # Returns
///
/// `Ok(())` on success, or a [`Error`] if dimensions mismatch.
///
/// # Errors
///
/// Returns [`Error::InvalidChannels`] if `src` does not have 3 channels.
/// Returns [`Error::SizeMismatch`] if `src` and `dst` dimensions differ.
///
/// # Panics
///
/// Panics if `dst` is not pre-allocated.
///
/// # Example
///
/// ```rust
/// let src = load_image("input.png")?;
/// let mut dst = Image::new(src.width(), src.height());
/// process(&src, &mut dst)?;
/// ```
```

### C++
```cpp
/// @brief Computes the dot product of two vectors.
///
/// Uses SIMD instructions for performance on x86-64. Requires vectors to have
/// the same length; behavior is undefined if lengths differ.
///
/// @param a First vector of length n.
/// @param b Second vector of length n.
/// @return Dot product as double precision.
///
/// @throws std::invalid_argument if a.size() != b.size().
///
/// @complexity Time O(n), space O(1). SIMD-optimized inner loop.
template <typename T>
double dot_product(const std::vector<T>& a, const std::vector<T>& b) {
    // Implementation
}
```

### Python
```python
def fetch_user_data(user_id: int, timeout: float = 5.0) -> dict:
    """Fetch user profile and activity from the cache or database.
    
    Attempts to retrieve data from Redis first; falls back to PostgreSQL if not
    found. Results are cached for 1 hour.
    
    Args:
        user_id: Unique user identifier. Must be positive.
        timeout: Request timeout in seconds. Defaults to 5.0.
    
    Returns:
        Dictionary containing 'profile' and 'activity' keys, or empty dict if
        user not found.
    
    Raises:
        ValueError: If user_id <= 0.
        TimeoutError: If both cache and database requests exceed timeout.
    
    Example:
        >>> data = fetch_user_data(123)
        >>> print(data['profile']['name'])
    """
    pass
```
 
### TypeScript
```typescript
/**
 * Validates and parses a JSON Web Token.
 *
 * Checks signature using the provided public key. Does not verify expiration;
 * callers must check the `exp` claim separately if needed.
 *
 * @param token - JWT string in the format `header.payload.signature`.
 * @param publicKey - PEM-encoded public key for signature verification.
 * @returns Decoded token payload as a discriminated union.
 * @throws {JWTError} If signature is invalid or token is malformed.
 *
 * @example
 * const token = "eyJhbGc...";
 * const payload = parseJWT(token, publicKey);
 * if (payload.type === 'user') {
 *   console.log(payload.userId);
 * }
 */
export function parseJWT(token: string, publicKey: string): TokenPayload {
  // Implementation
}
```
 
### Inline Comments
```rust
// Bad: restates the code
let x = x + 1; // increment x
 
// Good: explains why
let x = x + 1; // skip padding byte before alignment
 
// Bad: vague
// handle edge case
 
// Good: specific
// if queue is empty, timeout immediately instead of blocking indefinitely
```