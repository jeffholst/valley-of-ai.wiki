# Vercel Environment Setup

Use this guide to load the project's runtime configuration into Vercel. For the full variable table, file roles, and client/server split, see [Environment Variables Reference](Environment-Variables-Reference.md).

## Required Variables

At minimum, most production deployments need:

- `SUPABASE_URL`
- `SUPABASE_SECRET_KEY`
- `GITHUB_REPO`
- `GITHUB_SUGGESTIONS_TOKEN`
- `TURNSTILE_SECRET_KEY`
- `NEXT_PUBLIC_TURNSTILE_SITE_KEY`
- `NEXT_PUBLIC_MAIN_SITE_URL`
- `NEXT_PUBLIC_SITE_NAME`
- `NEXT_PUBLIC_GITHUB_URL`

Optional integrations include:

- `NEXT_PUBLIC_GA_MEASUREMENT_ID`
- `NEXT_PUBLIC_SOCIAL_X_URL`
- `NEXT_PUBLIC_SOCIAL_FACEBOOK_URL`
- `NEXT_PUBLIC_SOCIAL_INSTAGRAM_URL`
- `NEXT_PUBLIC_SOCIAL_DISCORD_URL`
- `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`

## Add Variables In The Dashboard

1. Open [vercel.com/dashboard](https://vercel.com/dashboard).
2. Select your project.
3. Open Settings -> Environment Variables.
4. Add each variable name and value.
5. Choose the environments that should receive it, usually Production and Preview.
6. Save the variables.
7. Redeploy the project so the new values are available at build and runtime.

## Add Variables With The CLI

```bash
vercel env add
vercel env pull
git push origin main
```

## After Setup

- Redeploy after every environment-variable change.
- Check the deployment logs if the build fails.
- Verify the live site can read votes, suggestions, and other configured integrations.

## Related Docs

- [Environment Variables Reference](Environment-Variables-Reference.md)
- [Supabase Setup Guide](Supabase-Setup-Guide.md)
- [Stripe Setup Guide](Stripe-Setup-Guide.md)