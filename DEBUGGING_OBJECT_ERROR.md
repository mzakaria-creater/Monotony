# 🔍 Debugging Guide - "Cannot convert object to primitive value"

## Error Pattern

The error occurs when trying to render an object directly in JSX without converting it to a primitive (string, number, boolean).

## Common Causes

### 1. Date Objects
```typescript
// ❌ Wrong
<div>{someDate}</div>
<div>{payment.timestamp}</div>

// ✅ Correct
<div>{someDate.toLocaleString()}</div>
<div>{new Date(payment.timestamp).toLocaleString()}</div>
```

### 2. Objects in Arrays
```typescript
// ❌ Wrong
{items.map(item => <div key={item}>{item}</div>)}

// ✅ Correct  
{items.map(item => <div key={item.id}>{item.name}</div>)}
```

### 3. Style Objects (Usually fine, but check inline)
```typescript
// ✅ Usually OK
<div style={{ color: 'red' }} />

// ❌ Wrong if object is passed as string
<div style={`${styleObject}`} />
```

## Files Already Fixed

1. ✅ `/src/app/pages/payments/PaymentProcessing.tsx` - Line 467
   - Fixed: `{payment.timestamp}` → `{new Date(payment.timestamp).toLocaleString()}`

2. ✅ `/src/app/pages/checkout/EnhancedCheckoutFlow.tsx`
   - Fixed import path

3. ✅ `/src/app/pages/HostedPayment.tsx`
   - Fixed import path

4. ✅ `/src/app/pages/PaymentLink.tsx`
   - Fixed import path

## How to Debug

1. Look at the component stack trace
2. Find the component mentioned in "at Lazy"
3. Search for `.map()` calls in that component
4. Check what's being rendered inside the map
5. Look for Date objects, complex objects, or objects being used as strings

## Quick Test

Add this to suspect components:
```typescript
console.log('Rendering data:', JSON.stringify(yourData, null, 2));
```

If it fails with "Converting circular structure" or similar, you have an object that shouldn't be rendered directly.

##Recommended Fix Pattern

For any data coming from API or state:
```typescript
// For dates
{someDate && new Date(someDate).toLocaleString()}

// For numbers
{someNumber?.toLocaleString() ?? '0'}

// For objects
{JSON.stringify(someObject)} // Only for debugging
{someObject.property} // Use specific property

// For arrays
{items.map((item, index) => (
  <div key={item.id || index}>
    {/* Render item properties, not the whole item */}
    {item.name}
  </div>
))}
```

## Stack Trace Analysis

The error mentions:
- `at Lazy` - Component is lazy-loaded
- `at Array.map` - Error happens during array mapping
- `Cannot convert object to primitive value` - Object being used where string/number expected

Look for patterns like:
- `{variable}` where variable is an object
- `key={object}` instead of `key={object.id}`
- Missing `.toString()`, `.toLocaleString()`, or property access

## If Error Persists

1. Check browser console for full component stack
2. Temporarily remove suspect lazy-loaded components from routes
3. Binary search: Comment out half the components, test, repeat
4. Check for recently added/modified pages
