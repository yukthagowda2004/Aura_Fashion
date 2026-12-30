# AURA Fashion

A static fashion and lifestyle storefront prototype. The pages are plain HTML and use Tailwind CSS and fonts from CDNs; there is no build step or backend.

## Pages

- Home: `/1._home_screen/code.html` (also the site root)
- Women's product listing: `/2._category_product_listing/code.html`
- Product detail: `/3._product_detail/code.html`
- Shopping bag: `/4._shopping_bag_cart/code.html`
- Checkout: `/5._checkout_flow/code.html`

Each page has responsive navigation for the five store categories and the five storefront modules. Selecting a category opens the shared product listing with that category selected. The Women's catalog is available; other categories show a coming-soon message until their products are added. The primary shopping flow is Home -> Product Listing -> Product Detail -> Shopping Bag -> Checkout.

The shopping and checkout pages are UI prototypes; they do not process orders or payments.

## Deploy to Netlify

1. Push this folder as the root of a GitHub repository.
2. In Netlify, choose **Add new site** → **Import an existing project** and connect that repository.
3. Leave the build command empty. Set the publish directory to `.` (or let Netlify read it from `netlify.toml`).
4. Deploy. The site root redirects to the home screen.

No environment variables are required. The CDN-hosted styles and fonts need an internet connection.

## Push to GitHub

From this folder in PowerShell, create an empty GitHub repository first, then replace `<your-repository-url>` with its HTTPS or SSH URL:

```powershell
git init
git add .
git commit -m "Prepare AURA site for Netlify"
git branch -M main
git remote add origin <your-repository-url>
git push -u origin main
```
