# Deployment Verification Guide

This document describes how to use Chrome DevTools MCP for verifying deployments of Ops Hub, Inventory Hub, and Arcade applications.

## Overview

Chrome DevTools MCP can be used to automate browser testing and performance verification for deployed applications. This fork includes specific configurations and test scenarios for validating deployment health across multiple hubs.

## Supported Applications

- **Ops Hub**: Operational dashboard and management interface
- **Inventory Hub**: Inventory management and tracking system  
- **Arcade**: Gaming/entertainment application platform

## Quick Start

### 1. Start the MCP Server

```bash
npx chrome-devtools-mcp@latest
```

Or with headless mode for CI/CD:

```bash
npx chrome-devtools-mcp@latest --headless
```

### 2. Configure Your MCP Client

Add to your MCP client configuration:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

### 3. Run Deployment Verification

Use the following prompts to verify deployments:

#### Ops Hub Verification

```
Verify Ops Hub deployment:
1. Navigate to [YOUR_OPS_HUB_URL]
2. Take a screenshot to confirm the page loads
3. Check the browser console for any errors
4. Verify the main dashboard is responsive
5. Report any critical issues
```

#### Inventory Hub Verification

```
Verify Inventory Hub deployment:
1. Navigate to [YOUR_INVENTORY_HUB_URL]
2. Take a screenshot of the main interface
3. Check for JavaScript console errors
4. Verify data tables are loading correctly
5. Test basic navigation between sections
6. Report performance metrics and any warnings
```

#### Arcade Verification

```
Verify Arcade deployment:
1. Navigate to [YOUR_ARCADE_URL]
2. Take screenshots of the landing and game pages
3. Check console for errors and warnings
4. Verify WebGL/canvas rendering is working (if applicable)
5. Test basic game loading and interaction
6. Report any performance issues
```

## Performance Testing

### Record Performance Traces

For deployment performance verification:

```
Analyze the performance of [URL]:
1. Start a performance trace
2. Wait for the page to fully load
3. Stop the trace and generate insights
4. Report load time, Core Web Vitals, and any bottlenecks
```

### Lighthouse Audits

Run comprehensive audits on your deployed applications:

```
Run a Lighthouse audit on [YOUR_DEPLOYMENT_URL] and report:
- Performance score
- Accessibility issues
- Best practices violations
- SEO recommendations
```

## Automated Testing Scenarios

### Login & Authentication

```
Test login flow for [APPLICATION_URL]:
1. Navigate to the login page
2. Fill in test credentials
3. Verify successful authentication
4. Check for any console errors
5. Take screenshots of authenticated state
```

### Form Testing

```
Test form submission on [YOUR_FORM_URL]:
1. Fill the form with test data
2. Submit the form
3. Verify success/error messages
4. Check network requests for proper API calls
5. Verify response handling
```

### Network Request Inspection

```
Inspect network requests to [YOUR_API_ENDPOINT]:
1. List all network requests
2. Check response status codes
3. Verify API response formats
4. Report any failed requests
5. Check response times and sizes
```

## Continuous Integration/Deployment

### Headless Mode Configuration

For CI/CD pipelines, use headless mode:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--headless",
        "--isolated"
      ]
    }
  }
}
```

### Performance Baseline Comparison

```
Compare current performance against baseline for [URL]:
1. Record a performance trace
2. Extract key metrics (LCP, FID, CLS)
3. Compare against baseline values
4. Report any regressions
5. Generate a performance report
```

## Debugging Failed Deployments

### Console Error Investigation

```
Debug console errors on [YOUR_URL]:
1. Navigate to the URL
2. List all console messages
3. Filter for errors and warnings
4. Display stack traces
5. Identify root causes
```

### Network Issue Diagnosis

```
Diagnose network issues on [YOUR_URL]:
1. List all network requests
2. Filter for failed requests (status >= 400)
3. Check request/response details
4. Identify problematic endpoints
5. Report connection issues
```

### JavaScript Error Handling

```
Check JavaScript error handling on [YOUR_URL]:
1. Take a screenshot
2. Get all console messages
3. Evaluate any runtime errors
4. Check for unhandled promise rejections
5. Report stack traces
```

## Tools Reference

Key Chrome DevTools MCP tools for deployment verification:

- **`navigate_page`** - Navigate to application URLs
- **`take_screenshot`** - Capture application state
- **`list_console_messages`** - Check for errors/warnings
- **`list_network_requests`** - Monitor API calls and resources
- **`performance_start_trace` / `performance_stop_trace`** - Record performance metrics
- **`performance_analyze_insight`** - Get actionable performance insights
- **`lighthouse_audit`** - Run comprehensive accessibility/performance audits
- **`evaluate_script`** - Execute custom JavaScript for validation
- **`fill_form` / `click`** - Simulate user interactions

## Best Practices

1. **Use isolated mode** for concurrent deployments to avoid profile conflicts
2. **Enable headless mode** for CI/CD environments
3. **Set reasonable timeouts** when waiting for slow deployments
4. **Capture screenshots** at key verification points for documentation
5. **Monitor console messages** for deprecation warnings and errors
6. **Check network requests** for API failures or slow endpoints
7. **Record traces** for performance baselines before and after deployments
8. **Create test suites** for repeated deployment verification

## Troubleshooting

### Connection Issues

If the MCP server fails to connect to Chrome:

1. Ensure Chrome is installed and accessible
2. Check that the debugging port is available
3. Verify network connectivity to deployment URLs
4. Review logs with `--log-file` option

### Performance Trace Issues

If traces fail to record:

1. Ensure the page is fully loaded before stopping trace
2. Check for JavaScript errors preventing trace completion
3. Verify Chrome version supports DevTools API
4. Try with `--isolated` flag for clean profile

### Authentication Issues

For deployments requiring authentication:

1. Use `fill_form` to enter credentials
2. Wait for POST request to complete
3. Verify session cookies are set
4. Check for CORS or CSRF issues in console

## See Also

- [Tool Reference](./tool-reference.md)
- [Slim Tool Reference](./slim-tool-reference.md) (for basic verification)
- [Troubleshooting Guide](./troubleshooting.md)
- [Design Principles](./design-principles.md)
