# Caching Implementation

## Overview

This implementation adds ETag-based caching to the Lybi backend API to improve performance and reduce server load by returning 304 Not Modified responses when data hasn't changed.

## Features

### ETag-Based Caching
- Generates ETags from response content using MD5 hash
- Compares client's `If-None-Match` header with generated ETag
- Returns 304 Not Modified when data hasn't changed
- Returns full response with new ETag when data has changed

### Cache Control Headers
- Sets appropriate `Cache-Control` headers
- Configurable cache duration per route
- Supports `Vary` headers for different response variants

### Memory Cache (Optional)
- In-memory caching for frequently accessed data
- Configurable cache duration and key generation
- Automatic cache invalidation based on time

## Implementation

### Cache Middleware

The `cacheMiddleware` function is the main caching implementation:

```typescript
cacheMiddleware({ 
  maxAge: 300,        // Cache duration in seconds (default: 300)
  etag: true,         // Enable ETag generation (default: true)
  vary: ['Authorization'] // Headers to vary cache by
})
```

### Applied Routes

The following routes now have caching enabled:

1. **Library Routes**
   - `GET /api/v1/libraries/:libraryUserName` - 5 minutes cache
   - `GET /api/v1/libraries/search` - 5 minutes cache
   - `GET /api/v1/libraries/seo/all` - 10 minutes cache
   - `GET /api/v1/libraries/seo/:libraryUserName` - 10 minutes cache

2. **Seat Filler Routes**
   - `GET /api/v1/seat-fillers/dashboard` - 1 minute cache

3. **Booking Routes**
   - `GET /api/v1/bookings/business/my-bookings` - 30 seconds cache

## How It Works

1. **First Request**: Client makes a request without `If-None-Match` header
   - Server processes the request and generates ETag from response
   - Server sends full response with ETag header
   - Client caches the response and ETag

2. **Subsequent Requests**: Client includes `If-None-Match` header with cached ETag
   - Server generates ETag from current response
   - If ETags match: Server returns 304 Not Modified (no body)
   - If ETags differ: Server returns full response with new ETag

## Benefits

- **Reduced Bandwidth**: 304 responses have no body
- **Improved Performance**: Faster response times for unchanged data
- **Better User Experience**: Faster page loads
- **Reduced Server Load**: Less processing for cached data

## Configuration

### Cache Duration Guidelines

- **Static Data** (SEO, library info): 5-10 minutes
- **Semi-dynamic Data** (dashboard): 1-5 minutes
- **Dynamic Data** (bookings): 30 seconds - 1 minute

### Vary Headers

Use `vary` option when responses differ based on headers:

```typescript
// Different responses for authenticated vs unauthenticated users
cacheMiddleware({ 
  maxAge: 300, 
  vary: ['Authorization'] 
})
```

## Testing

To test the caching:

1. Make a request to a cached endpoint
2. Note the ETag in the response headers
3. Make the same request with `If-None-Match: <etag>` header
4. Should receive 304 Not Modified response

## Monitoring

The middleware logs cache hits and misses:

```
Cache hit for /api/v1/libraries/twigo - returning 304
Cache miss for /api/v1/libraries/twigo - returning 200
```

## Future Enhancements

- Redis-based distributed caching
- Cache warming strategies
- Cache invalidation webhooks
- Cache analytics and metrics 