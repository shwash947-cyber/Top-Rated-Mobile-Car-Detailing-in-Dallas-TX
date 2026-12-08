# Top-Rated Mobile Car Detailing in Dallas, TX

A luxury, animated landing page for mobile car detailing in Dallas, TX, optimized for the keyword **"24 hour car wash dallas"**.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Main page: SEO content (1,000+ words), luxury gold-and-black theme, animations, images with ALT text |
| `robots.txt` | Tells search engines which pages to crawl and where the sitemap is |
| `sitemap.xml` | Lists the page URL for search engine indexing |
| `README.md` | Setup and maintenance notes |

## Before You Publish

1. **Replace the domain.** Change `https://www.yourdomain.com` in these files:
   - `index.html` (canonical link, Open Graph URL, JSON-LD)
   - `robots.txt` (Sitemap line)
   - `sitemap.xml` (`<loc>`)
2. **Verify images.** The images use Unsplash HTTPS URLs. Open each one in a browser to confirm it loads. If any link is broken, replace the `src` with a working image URL or your own photo, and keep descriptive ALT text.
3. **Update the brand name.** "Premium Auto Care" in the header and the footer text are placeholders. Replace them with your business name.
4. **Check the year.** The footer uses 2026. Update it as needed.
5. **Update the lastmod date** in `sitemap.xml` whenever you change the page.

## SEO Notes

- Primary keyword: **24 hour car wash dallas**
- Secondary keywords: mobile car detailing Dallas TX, ceramic coating Dallas, paint correction Dallas, interior car detailing Dallas
- One H1 per page, with logical H2 and H3 headings
- Semantic HTML: `header`, `main`, `section`, `article`, `figure`, `figcaption`, `footer`
- Internal and external links: the only link is the "See More" anchor in the second introduction paragraph, pointing to `https://www.shwash.co/dallas-tx`
- No phone number or call button, as requested
- JSON-LD structured data included (no telephone field)
- Images are responsive (`width: 100%`, `height: auto`) and use `loading="lazy"` except the hero image

## Accessibility and Performance

- `prefers-reduced-motion` disables all animations for users who need them off
- Scroll animations use IntersectionObserver with no external JavaScript libraries
- Only two external resources: Google Fonts and the Unsplash images

## Customization Tips

- **Colors:** Edit the CSS variables in `:root` (`--gold`, `--black`, and so on)
- **Fonts:** Change the Google Fonts link and the `font-family` values
- **Content:** Add real customer reviews, certifications, and before-and-after photos to build trust and improve rankings
- **Images:** Replace stock photos with your own work when available, since original photos tend to rank better and convert better

## Deployment

Upload all four files to the root directory of your web host, then submit `https://www.yourdomain.com/sitemap.xml` in Google Search Console.
