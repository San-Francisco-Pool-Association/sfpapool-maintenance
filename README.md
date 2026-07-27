# SFPA Pool Maintenance Page

Temporary maintenance page for sfpapool.org

## Deployment

This site is designed to be deployed via GitHub Pages.

### Setup Instructions

1. Create a new repository on GitHub named `sfpapool-maintenance`
2. Push this code to the repository:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/sfpapool-maintenance.git
   git add .
   git commit -m "Initial commit: SFPA maintenance page"
   git branch -M main
   git push -u origin main
   ```

3. Enable GitHub Pages:
   - Go to repository Settings > Pages
   - Under "Source", select "Deploy from a branch"
   - Select "main" branch and "/ (root)" folder
   - Click Save

4. Your site will be available at: `https://YOUR_USERNAME.github.io/sfpapool-maintenance/`

### DNS Configuration (Hover)

To point sfpapool.org to this maintenance page:

1. Log in to Hover
2. Go to your domain sfpapool.org
3. Update DNS records:
   - For apex domain (sfpapool.org):
     - Add/Update A records to point to GitHub Pages IPs:
       - 185.199.108.153
       - 185.199.109.153
       - 185.199.110.153
       - 185.199.111.153

   - For www subdomain:
     - Add CNAME record: `www` → `YOUR_USERNAME.github.io`

4. In GitHub repository settings, add custom domain:
   - Go to Settings > Pages
   - Under "Custom domain", enter: `sfpapool.org`
   - Check "Enforce HTTPS" (after DNS propagates)

5. DNS propagation may take up to 48 hours

## Sections

- **West Coast Challenge**: Tournament information
- **Contact**: Email, mailing address, and social media links
- **Important Dates**: Upcoming events and deadlines

## Maintenance

To update content, simply edit `index.html` and commit changes. GitHub Pages will automatically rebuild and deploy.
