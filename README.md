# Fomfa.imgg - Image Hosting Service

A simple, fast, and reliable image hosting service powered by Supabase and Vercel.

## Features

- **Fast Image Delivery**: Images are proxied through Vercel's edge network for optimal performance
- **Supabase Storage**: Reliable backend storage with Supabase
- **Global CDN**: Low latency access worldwide
- **Web Analytics**: Integrated Vercel Web Analytics for visitor tracking

## URL Structure

Images are accessed through the `/img/` path:
```
https://your-domain.com/img/your-image-path
```

This automatically proxies to:
```
https://ikoafvxeiojiopvlqbgt.supabase.co/storage/v1/object/public/foto/your-image-path
```

## Vercel Web Analytics

This project has Vercel Web Analytics integrated. The analytics script is included in `index.html`:

```html
<script>
  window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
</script>
<script defer src="/_vercel/insights/script.js"></script>
```

### Enabling Analytics on Vercel

1. Go to your [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your project
3. Click on the **Analytics** tab
4. Click **Enable** to activate Web Analytics
5. Deploy your project

Once deployed and analytics is enabled, the analytics script will automatically start tracking:
- Page views
- Visitor metrics
- Performance data

### Viewing Analytics Data

After deployment and once visitors start accessing your site:
1. Go to your Vercel Dashboard
2. Select your project
3. Click on the **Analytics** tab
4. View your data and filter as needed

## Deployment

Deploy to Vercel with:
```bash
vercel deploy
```

Or connect your Git repository for automatic deployments on every push to main.

## Configuration

The `vercel.json` file contains the routing configuration:
- Rewrites `/img/*` paths to Supabase storage
- Disables trailing slashes

## License

© 2026 Fomfa.imgg
