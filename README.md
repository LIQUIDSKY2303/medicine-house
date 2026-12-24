# Medicine House

Demo website for a pharmaceutical company that makes hospital injectables. It is one self-contained page, `index.html`, with no build step.

All products, people, figures and news in it are sample content. Replace them before using the site for a real company.

## View it

Download `index.html` and open it in a browser.

To put it online with GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch**, pick the `click` branch and the `/ (root)` folder, then **Save**. On a free GitHub plan the repository has to be public for this.

## Sections

| Address | What it shows |
| --- | --- |
| `#home` | Opening scene, key figures, divisions, latest news |
| `#about` | Company story, timeline, leadership, countries |
| `#products` | Searchable catalogue with division and form filters |
| `#manufacturing` | Freeze-drying cycle, plants, batch checks |
| `#research` | Dual-chamber bag demo, pipeline |
| `#investors` | Revenue, division split, quarterly results, dates |
| `#news` | Press releases by topic |
| `#careers` | Open roles by location |
| `#contact` | Enquiry form, side effect and product fault reports |

## Change it

- **Colours:** the `:root` block at the top of the `<style>` section.
- **Products, plants, news, jobs and figures:** the lists at the top of the `<script>` section. Totals on the home page are worked out from these lists.
- **Headlines and body text:** the HTML for each section.

The contact form checks its fields but does not send anything. Connect it to a form service or your own server before going live.
