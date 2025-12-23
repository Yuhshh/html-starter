---
name: HTML Starter
slug: html-starter-with-analytics
description: HTML5 template with analytics and advanced routing configuration.
deployUrl: https://vercel.com/new/clone?repository-url=https://github.com/vercel/examples/tree/main/solutions/html&project-name=html
relatedTemplates:
  - nextjs-boilerplate
---

# HTML Starter

This is a starter HTML5 template which is configured with Vercel Web Analytics (through a `script` tag), advanced routing with [Vercel Edge Middleware](https://vercel.com/docs/concepts/functions/edge-middleware), as well as basic styles.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/vercel/examples/tree/main/solutions/html&project-name=html)

## Getting Started with Vercel Web Analytics

This guide will help you understand and use Vercel Web Analytics on your project. The HTML starter template comes pre-configured with Web Analytics - no additional package installation is required!

### Prerequisites

- A Vercel account. If you don't have one, you can [sign up for free](https://vercel.com/signup).
- A Vercel project. If you don't have one, you can [create a new project](https://vercel.com/new).
- The Vercel CLI installed (optional but recommended):

```bash
npm i -g vercel
```

### Enable Web Analytics in Vercel

1. Go to your [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your Project
3. Click the **Analytics** tab
4. Click **Enable** from the dialog

> **Note:** Enabling Web Analytics will add new routes (scoped at `/_vercel/insights/*`) after your next deployment.

### How It's Configured in This Template

For plain HTML sites, the analytics are configured by adding the following script to your `.html` files:

```html
<script>
  window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
</script>
<script defer src="/_vercel/insights/script.js"></script>
```

This template already includes this configuration in the `<head>` section of `index.html`:

```html
<script defer src="/_vercel/insights/script.js"></script>
```

**Important Notes:**

- When using the HTML implementation, there is **no need to install** the `@vercel/analytics` package
- However, there is **no route support** with this implementation
- The script will automatically track page views and visitor analytics

### Deploy Your App to Vercel

Deploy this starter template using one of these methods:

**Using the Vercel CLI:**

```bash
vercel deploy
```

**Using Git Integration (Recommended):**

We recommend [connecting your project's Git repository](https://vercel.com/docs/git) to Vercel, which will enable automatic deployments of your latest commits to main.

Once your app is deployed, it will start tracking visitors and page views.

### Verify Web Analytics is Working

After deployment, you should see a Fetch/XHR request to `/_vercel/insights/view` in your browser's Network tab when you visit any page. This confirms that analytics tracking is active.

### View Your Data in the Dashboard

Once your app is deployed and users have visited your site:

1. Go to your [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your project
3. Click the **Analytics** tab

After a few days of visitor data, you'll be able to start exploring your data by viewing the analytics panels.

## Advanced Features

### Custom Events (Pro & Enterprise Plans)

Users on Pro and Enterprise plans can add custom events to track user interactions such as:
- Button clicks
- Form submissions
- Purchases
- Other user interactions

Learn more in the [Custom Events Documentation](https://vercel.com/docs/analytics/custom-events).

### Privacy and Compliance

Vercel Web Analytics is designed with privacy in mind. Learn more about how Vercel supports [privacy and data compliance standards](https://vercel.com/docs/analytics/privacy-policy).

## Project Structure

This template includes:

- **index.html** - Main HTML file with Web Analytics configured
- **middleware.js** - Vercel Edge Middleware for security headers
- **package.json** - Project configuration

### Security Headers

The template includes security headers configured through `middleware.js`:

- `Referrer-Policy: origin-when-cross-origin`
- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `X-DNS-Prefetch-Control: on`
- `X-Frame-Options: DENY`

Learn more about [Vercel Edge Middleware](https://vercel.com/docs/concepts/functions/edge-middleware).

## Fast gzip Compression

To ensure the smallest possible file sizes for your static assets, the Vercel Edge Network compresses files by default using gzip. You can also optionally use brotli compression.

Learn more about [compression](https://vercel.com/docs/concepts/edge-network/compression).

## Git Integration

Deploying updates to your site is as simple as `git push` thanks to Vercel's advanced [Git Integration](https://vercel.com/docs/concepts/git). Support for GitHub, GitLab, and Bitbucket is zero-configuration.

## Next Steps

Now that you have Vercel Web Analytics set up, explore these topics to learn more:

- [Learn how to use the @vercel/analytics package](https://vercel.com/docs/analytics/package) (for framework-specific implementations)
- [Learn how to set custom events](https://vercel.com/docs/analytics/custom-events) (Pro & Enterprise)
- [Learn about filtering data](https://vercel.com/docs/analytics/filtering)
- [Read about privacy and compliance](https://vercel.com/docs/analytics/privacy-policy)
- [Explore pricing and limits](https://vercel.com/docs/analytics/limits-and-pricing)
- [Troubleshooting](https://vercel.com/docs/analytics/troubleshooting)

## Using with Other Frameworks

If you're using this template as a starting point for a project with a specific framework (Next.js, React, Vue, Svelte, etc.), you may want to use the `@vercel/analytics` package for better integration and route support.

Install the package:

```bash
npm install @vercel/analytics
# or
yarn add @vercel/analytics
# or
pnpm add @vercel/analytics
# or
bun add @vercel/analytics
```

Then follow the framework-specific instructions in the [Vercel Analytics Documentation](https://vercel.com/docs/analytics).
