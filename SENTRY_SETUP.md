# Sentry Error Tracking - Press2Pay

## Setup Complete ✅

Sentry error tracking with Supabase integration has been successfully integrated into Press2Pay.

## Configuration

### 1. Get Your Sentry DSN

1. Go to [Sentry.io](https://sentry.io/)
2. Create a new project or use an existing one
3. Copy your DSN from Project Settings → Client Keys (DSN)

### 2. Add Environment Variable

Create a `.env` file in the root directory:

```bash
VITE_SENTRY_DSN=https://your-sentry-dsn@sentry.io/your-project-id
```

## Features Enabled

### 🔍 Error Tracking
- **Automatic Error Capture**: All unhandled errors are automatically sent to Sentry
- **React Error Boundaries**: Component errors are caught and reported
- **Supabase Integration**: Database errors and queries are tracked

### 📊 Performance Monitoring
- **Transaction Tracking**: API calls and page loads are monitored
- **Tracing**: Full request/response cycles are tracked
- **Breadcrumbs**: User actions leading to errors are recorded

### 🎬 Session Replay
- **Error Sessions**: 100% of sessions with errors are recorded
- **Random Sampling**: 10% of normal sessions are recorded for analysis

### 🔒 User Context
- **User Identification**: Authenticated users are tracked with their info
- **Custom Tags**: Press2Pay specific tags are added to all events

## Usage Examples

### Basic Error Tracking

```typescript
import { captureError, captureMessage } from '@/lib/sentryUtils';

try {
  // Your code
  processPayment();
} catch (error) {
  captureError(error as Error, {
    paymentId: 'TRX-123',
    merchantId: 'MER-456',
  });
}
```

### Track User Actions

```typescript
import { addBreadcrumb } from '@/lib/sentryUtils';

addBreadcrumb('Payment initiated', 'payment', {
  amount: 1000,
  currency: 'EGP',
});
```

### Set User Context (on login)

```typescript
import { setUser, clearUser } from '@/lib/sentryUtils';

// After successful login
setUser({
  id: user.id,
  email: user.email,
  username: user.username,
  role: user.role,
});

// On logout
clearUser();
```

### Performance Tracking

```typescript
import { startTransaction } from '@/lib/sentryUtils';

const transaction = startTransaction('checkout-flow', 'payment');

// Your checkout logic here

transaction.finish();
```

### Async Function Wrapping

```typescript
import { wrapAsync } from '@/lib/sentryUtils';

const createPayment = wrapAsync(async (amount: number) => {
  // Your async code
  return await api.createPayment(amount);
}, 'create-payment');
```

## Error Boundary

The app includes an enhanced error boundary that:
- ✅ Catches React component errors
- ✅ Reports to Sentry with full context
- ✅ Shows user-friendly error UI
- ✅ Provides error ID for support
- ✅ Allows users to submit feedback

## Integration with Supabase

Sentry automatically tracks:
- 📝 All Supabase queries
- ❌ Database errors
- ⏱️ Query performance
- 🔄 Real-time subscription errors

## Dashboard Access

View your errors at: `https://sentry.io/organizations/your-org/issues/`

## Best Practices

1. **Always provide context** when capturing errors
2. **Use breadcrumbs** to track user journey
3. **Set user context** after authentication
4. **Clear user context** on logout
5. **Monitor performance** for critical flows

## Support

For questions or issues:
- Sentry Docs: https://docs.sentry.io/
- Supabase Integration: https://github.com/supabase/sentry-js-integration

---

**Status**: ✅ Fully Configured & Ready
**Environment**: Development & Production
**Team**: Press2Pay Engineering
