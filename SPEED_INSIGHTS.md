# Getting started with Vercel Speed Insights

This guide will help you get started with using Vercel Speed Insights on your Express.js project. Since Express is a backend framework, Speed Insights is typically implemented on the frontend/client side. However, this guide covers integration patterns for Express-based applications.

## Prerequisites

- A Vercel account. If you don't have one, you can [sign up for free](https://vercel.com/signup).
- A Vercel project. If you don't have one, you can [create a new project](https://vercel.com/new).
- The Vercel CLI installed. If you don't have it, you can install it using the following command:

```bash
npm i -g vercel
```

Or using your preferred package manager:

```bash
pnpm i -g vercel
yarn global add vercel
bun add -g vercel
```

## Enable Speed Insights in Vercel

On the [Vercel dashboard](/dashboard), select your Project followed by the **Speed Insights** tab. Then, select **Enable** from the dialog.

> **💡 Note:** Enabling Speed Insights will add new routes (scoped at `/_vercel/speed-insights/*`) after your next deployment.

## Add `@vercel/speed-insights` to your project

Since this is an Express backend, Speed Insights is typically used on the frontend client. If you have a separate frontend application that consumes this Express API, refer to the framework-specific instructions below:

Using the package manager of your choice, add the `@vercel/speed-insights` package to your frontend project:

```bash
npm i @vercel/speed-insights
pnpm i @vercel/speed-insights
yarn i @vercel/speed-insights
bun i @vercel/speed-insights
```

## Frontend Integration Examples

### Next.js

If you have a Next.js application consuming this Express API:

**For Next.js 13.5+:**

```ts
// pages/_app.tsx
import type { AppProps } from 'next/app';
import { SpeedInsights } from '@vercel/speed-insights/next';

function MyApp({ Component, pageProps }: AppProps) {
  return (
    <>
      <Component {...pageProps} />
      <SpeedInsights />
    </>
  );
}

export default MyApp;
```

**For Next.js App Router (13.5+):**

```ts
// app/layout.tsx
import { SpeedInsights } from "@vercel/speed-insights/next";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <head>
        <title>Your App</title>
      </head>
      <body>
        {children}
        <SpeedInsights />
      </body>
    </html>
  );
}
```

**For Next.js < 13.5:**

```tsx
import { SpeedInsights } from "@vercel/speed-insights/react";
import { useRouter } from "next/router";

export default function Layout() {
  const router = useRouter();
  return <SpeedInsights route={router.pathname} />;
}
```

### React (Create React App)

```ts
import { SpeedInsights } from '@vercel/speed-insights/react';

export default function App() {
  return (
    <div>
      {/* Your app components */}
      <SpeedInsights />
    </div>
  );
}
```

### Vue.js

```vue
<script setup lang="ts">
import { SpeedInsights } from '@vercel/speed-insights/vue';
</script>

<template>
  <div>
    <!-- Your app components -->
    <SpeedInsights />
  </div>
</template>
```

### Svelte / SvelteKit

```ts
// src/routes/+layout.ts
import { injectSpeedInsights } from "@vercel/speed-insights/sveltekit";

injectSpeedInsights();
```

### Plain HTML

Add the following scripts before the closing `</body>` tag:

```html
<script>
  window.si = window.si || function () { (window.siq = window.siq || []).push(arguments); };
</script>
<script defer src="/_vercel/speed-insights/script.js"></script>
```

## Configure Express to Support Frontend Speed Insights

If you're serving a frontend from your Express application, ensure your frontend assets and Speed Insights configuration are properly accessible:

```ts
import express from 'express'
import path from 'path'

const app = express()

// Serve static files (frontend build)
app.use(express.static(path.join(__dirname, 'public')))

// API routes
app.get('/api/data', (req, res) => {
  res.json({ message: 'Hello from Express' })
})

// Ensure frontend routing works with Speed Insights
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'index.html'))
})

export default app
```

## Deploy your app to Vercel

You can deploy your app to Vercel's global CDN by running the following command from your terminal:

```bash
vercel deploy
```

Alternatively, you can [connect your project's git repository](/docs/git#deploying-a-git-repository), which will enable Vercel to deploy your latest pushes and merges to main.

Once your app is deployed, it's ready to begin tracking performance metrics.

> **💡 Note:** If everything is set up correctly, you should be able to find the `/_vercel/speed-insights/script.js` script in the HTTP responses from your application.

## View your data in the dashboard

Once your app is deployed and users have visited your site, you can view the data in the dashboard.

To do so, go to your [dashboard](/dashboard), select your project, and click the **Speed Insights** tab.

After a few days of visitors, you'll be able to start exploring your metrics. For more information on how to use Speed Insights, see [Using Speed Insights](/docs/speed-insights/using-speed-insights).

Learn more about how Vercel supports [privacy and data compliance standards](/docs/speed-insights/privacy-policy) with Vercel Speed Insights.

## Next steps

Now that you understand how to integrate Vercel Speed Insights with Express, explore the following topics:

- [Learn how to use the `@vercel/speed-insights` package](/docs/speed-insights/package)
- [Learn about metrics](/docs/speed-insights/metrics)
- [Read about privacy and compliance](/docs/speed-insights/privacy-policy)
- [Explore pricing](/docs/speed-insights/limits-and-pricing)
- [Troubleshooting](/docs/speed-insights/troubleshooting)
