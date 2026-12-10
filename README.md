# Dr. Uma Naidoo website: static site for Netlify

A plain HTML, CSS and JavaScript site. There is no build step and nothing to install.

## Deploy

**Quickest:** in Netlify, go to Sites → Add new site → Deploy manually, and drag this whole folder (or the zip) onto the page.

**From Git:** commit this folder to a repository, connect it in Netlify, leave the build command empty, and set the publish directory to the folder root (`.`). The included `netlify.toml` already sets this.

## Pages

| File | Page |
|---|---|
| `index.html` | Home / landing page |
| `about.html` | About Dr. Uma |
| `books.html` | All three books |
| `mental-clarity-diet.html` | The Mental Clarity Diet preorder page |
| `courses.html` | Course and mini-courses |
| `food-for-mood.html` | Food for Mood campaign, mood foods, and recipes |
| `account.html` | Sign in / create account (design only) |
| `cart.html` | Shopping cart (design only) |

- `recipes.js` holds the recipe data used by `food-for-mood.html`.
- `images/` holds all images and the favicon. Recipe photos are in `images/recipes/`, named to match the recipe IDs in `recipes.js`.
- Fonts load from Google Fonts (Cormorant Garamond and Jost).
- All styling is inline in each page.

## Still to connect before launch

1. **Store, cart, and accounts.** `cart.html` and `account.html` are working visual designs with sample products, but they are not connected to a store. Connect them to the shop platform (for example Shopify, Shopify Buy Button, or Snipcart), or point the Account and Cart header links at the existing store.
2. **Email sign-up forms.** These are the free chapter, the newsletter, and the preorder bonus claim. Connect them to Substack, the email provider, or Netlify Forms. To use Netlify Forms, add `name="..."` to each form and its inputs, add `data-netlify="true"`, and change the buttons to `type="submit"`.
3. **Links marked `href="#"`.** These are retailer links, course links, the Mood Food Protocol, social profiles, Terms, and Privacy. Each needs its real URL.
4. **Placeholders in square brackets.** Search the files for `[`, for example `[PRICE]`, `[SUBTOTAL]`, `[AMOUNT]` (six recipe amounts), `[KEYNOTE TOPIC 1]`, `[HOW OFTEN IT ARRIVES]`, and the Mental Clarity Kitchen description.
5. **Press logos.** The "As Featured In" logos in `images/press/` were cut from the small images on Dr. Uma’s bio sheet and recolored in plum. Swap in official SVG logos from each outlet’s media kit, using the same file names, before launch.
6. **Video.** On the home page, the "Foods to Boost Your Mood" card links to YouTube. To play the video on the page instead, swap that card for:
   `<iframe src="https://www.youtube.com/embed/cNVT14aA2LM?start=279" title="Dr. Uma Naidoo" allowfullscreen style="width:100%; aspect-ratio:16/9; border:0"></iframe>`
7. **Mobile menu (optional).** On phones the menu wraps onto three short lines. A hamburger menu would tidy this.
