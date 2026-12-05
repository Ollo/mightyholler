# Sassy Static Sites

Just a simple repo template for eleventy static sites with nunjuck templating and sass support.

### Development

1. Clone the repo / use as template
2. `npm install`
3. `npm run start`
4. Profit! $$$

### Deployment

The site is hosted on Netlify and deploys automatically when `master` is pushed. Build settings live in `netlify.toml`.

1. `npm run build` to confirm the build passes locally
2. `npm run deploy:preview` to publish a draft URL for review (optional)
3. Commit and `git push origin master` to deploy to production
4. `npx netlify watch` to follow the build, or check Deploys in the Netlify dashboard

To publish a local build straight to production without going through Git, run `npm run deploy:prod`. Commit and push the same changes afterwards, since the next push to `master` replaces it.
