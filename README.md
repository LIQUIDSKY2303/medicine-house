# Medicine House

Demo website for a hospital supplier: surgical instruments, equipment, laparoscopy products and medicines. It is a plain web page with no build step. The pages are a soft sage green, light on every device, with no pure white areas. Pictures, charts and headings move gently as they appear, and stay still on devices set to reduce motion.

**What is real and what is not.** The instruments, equipment and laparoscopy products have real names, catalogue codes and sizes. Everything else (the company, its people, medicines, addresses, news and figures) is sample content. Replace it before using the site for a real company.

## View it

Choose **Code → Download ZIP**, unpack it and open `index.html` in a browser. Keep the files together, because the page needs `products.js` and the `img` folder beside it.

To put it online with GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch**, pick the `click` branch and the `/ (root)` folder, then **Save**. After that, every change to the branch goes live in about a minute. On a free GitHub plan the repository has to be public for this.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The pages, their styling and the script |
| `products.js` | 606 catalogue products, one per line |
| `img/` | Product pictures, in one folder for each range |

## Pages

| Address | What it shows |
| --- | --- |
| `#home` | Opening row of instruments, the four product ranges, a moving row of products, key figures, news |
| `#products` | All ranges and categories, with search by name or code |
| `#products-instruments` | General instruments: 272 products in 19 categories |
| `#products-equipment` | Equipment: 156 products in 14 categories |
| `#products-laparoscopy` | Laparoscopy: 178 products in 10 categories |
| `#products-medicines` | 35 sample medicines in 6 divisions |
| `#item-mayo-scissors` | One product: picture, codes, sizes, price request |
| `#about` | Company story, timeline, leadership, countries |
| `#manufacturing` | Freeze-drying cycle, plants, batch checks |
| `#research` | Dual-chamber bag demo, pipeline |
| `#investors` | Revenue, sales by division, quarterly results, dates |
| `#news` | Press releases by topic |
| `#careers` | Open roles by location |
| `#contact` | Enquiry form, side effect and product fault reports |

Add a category to a range to link straight to it, such as `#products-instruments-scissors`.

## Change it

- **A product:** find its line in `products.js` and edit it. To add one, copy a line and give it a new `id`. The notes at the top of the file explain each field.
- **A picture:** save it in `img` under the range's folder, then put its name in the product's `img` field. Use a white or clear background: the page tints white to match its own colour.
- **Colours:** the `:root` block at the top of the `<style>` section in `index.html`.
- **The moving row on the home page:** the `SHOW` list near the top of the `<script>` section holds the `id` of each product in it.
- **Motion:** to switch it off for everyone, find `const calm=` in the `<script>` section and set it to `{matches:true}`.
- **Medicines, plants, news, jobs and figures:** the lists at the top of the `<script>` section. Totals are worked out from these lists.
- **Headlines and body text:** the HTML for each section.

The contact form checks its fields but does not send anything. Connect it to a form service or your own server before going live.
