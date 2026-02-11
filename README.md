# URL Shortener

Self-hosted URL shortener with analytics.

## Features

- Custom short codes
- Click analytics
- QR code generation
- Link expiration
- Custom domains
- API access
- Dashboard UI

## Quick Start

```bash
# With Docker
docker run -p 3000:3000 jy02140251/url-shortener

# Or npm
npm install url-shortener
```

## API Usage

```typescript
import { UrlShortener } from 'url-shortener';

const shortener = new UrlShortener({
  redis: 'redis://localhost:6379',
  baseUrl: 'https://short.example.com',
});

// Create short URL
const { shortUrl, code } = await shortener.shorten('https://very-long-url.com/path');
// https://short.example.com/abc123

// With options
const link = await shortener.shorten('https://example.com', {
  customCode: 'my-link',
  expiresAt: new Date('2026-12-31'),
  maxClicks: 1000,
});

// Get analytics
const stats = await shortener.getStats('abc123');
// { clicks: 150, uniqueVisitors: 120, referrers: [...], countries: [...] }

// Generate QR code
const qrCode = await shortener.generateQR('abc123');
```

## Dashboard

Access dashboard at `http://localhost:3000/dashboard`

## License

MIT