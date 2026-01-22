# Vercel Deployment Troubleshooting

## Issue: MaxListenersExceededWarning & Failed to Reach Dev Server

### Symptoms
- `MaxListenersExceededWarning: Possible EventEmitter memory leak detected`
- `Failed to reach dev server at path "/" after 3 attempts`

### Root Causes
1. **Too many concurrent fetch requests** without proper timeout/abort handling
2. **Hanging API calls** that never complete
3. **Missing error handling** causing pages to hang during SSR

### Solutions Applied

#### 1. Added Request Timeouts
- Added 30-second timeout to all API requests
- Uses `AbortController` to properly cancel hanging requests
- Prevents memory leaks from accumulating event listeners

#### 2. Added Error Handling
- Wrapped API calls in try-catch blocks
- Graceful fallbacks for failed API requests
- Prevents pages from hanging during SSR

#### 3. Next.js Configuration
- Configured fetch properly for Next.js 16
- Added proper request handling

### Files Modified
- `src/lib/vendure/api.ts` - Added timeout and error handling
- `src/components/home/filter-section-wrapper.tsx` - Added error handling
- `next.config.ts` - Updated configuration

### Testing
After deploying, verify:
1. ✅ Page loads without hanging
2. ✅ API calls complete within 30 seconds
3. ✅ No MaxListenersExceededWarning in logs
4. ✅ Failed API calls show graceful error messages

### If Issues Persist

#### Check Environment Variables
Ensure `NEXT_PUBLIC_VENDURE_SHOP_API_URL` is set correctly in Vercel:
- Go to Project Settings → Environment Variables
- Verify the URL is correct and accessible

#### Check API Accessibility
- Verify your Vendure API is accessible from Vercel's servers
- Check CORS configuration on your Vendure backend
- Test API endpoint directly: `curl https://your-api.com/shop-api`

#### Reduce Concurrent Requests
If still seeing warnings, consider:
- Reducing number of parallel API calls
- Using request deduplication
- Implementing request queuing

### Monitoring
- Check Vercel logs for specific error messages
- Monitor API response times
- Watch for timeout errors
