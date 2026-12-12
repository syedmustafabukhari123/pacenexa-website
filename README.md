# PaceNexa Sportswear Website

Custom sportswear manufacturer & exporter — Sialkot, Pakistan.
Static website (HTML/CSS/JS), hosted on GitHub Pages.

- Live (temporary): https://syedmustafabukhari123.github.io/pacenexa-website/
- Contact: WhatsApp +92 307 4195717 · syedmustafabukhari123@gmail.com
- Facebook: https://www.facebook.com/pacenexa01 · Instagram: https://www.instagram.com/pacenexa

## When the custom domain is bought
1. Add a `CNAME` file in this repo root containing the domain (e.g. `pacenexa.com`).
2. At the domain registrar, add DNS records:
   - A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME for `www`: syedmustafabukhari123.github.io
3. In repo Settings → Pages, set the custom domain and enforce HTTPS once the certificate is issued.
4. Submit `https://<domain>/sitemap.xml` in Google Search Console and request indexing.
5. Add the Google Analytics Measurement ID (placeholder marked in index.html head) and a cookie consent banner.
