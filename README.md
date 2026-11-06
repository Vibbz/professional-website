# Etienne Phillips website

Plain HTML and CSS. No installation or build step is required. Open `index.html` in a browser to view the site.

## Quick editing guide

| Change | File |
| --- | --- |
| Biography, recognition, interviews, reading recommendation | index.html |
| Music captions and chart order | music.html |
| Colors, spacing, typography, phone layout | styles.css |
| Replace the CV | assets/cv.pdf (also cv.pdf and Curriculum_Vitae.pdf at the root, which are kept as legacy URLs) |
| Replace the portrait | assets/portrait.jpg |

The HTML is indented and contains comments identifying editable areas. The sidebar appears in each page: update index.html and music.html if you change contact details or navigation. The stylesheet is shared, so design changes apply to every page.

### Edit text or links

Open the appropriate HTML file in a text editor, search for the text you want to change, and edit it between the tags. Link destinations are inside `href="..."`; visible labels are between `<a>` and `</a>`. Save and refresh your browser. Keep surrounding tags intact.

### Reorder or add music charts

Each chart is one `<figure> ... </figure>` block. Move the entire block to reorder it. To add a chart, copy a block, give its `id` a unique name, and update both links, the image path, the caption, and the image's alt description. Put the new image in assets/.

Charts have descriptive filenames such as top-albums-2024.png. The all-time top 100 comes first, followed immediately by 2024. Album rankings remain in the original chart images.

### Change the design

The top of styles.css defines the main colors in :root. Mobile layout rules are near the bottom. Each declaration is on its own line.

## CV

The CV link in the sidebar and the homepage button point directly to assets/cv.pdf. To update the CV, replace that file (and the two root copies). cv.html is only a redirect to the PDF so old links keep working.

## Publish on GitHub Pages

Upload this folder's contents to a repository, with index.html at its root. Configure GitHub Pages to publish the branch's root folder. Relative links allow the site to work under a repository URL. The .nojekyll file is included.

Content was copied from https://sites.google.com/view/ephil on October 6, 2026. Your original website has not been changed.

## Homepage photos

The three original homepage photos are in assets/category-theory-talk.jpg, assets/conference-photo.jpg, and assets/mathematics-event.jpg. Their image tags are in the commented HOMEPAGE PHOTOS section at the end of index.html. Images display fully without cropping.

## AI Risk Essay

The AI Risk Essay link points directly to the Substack post (https://vibbz.substack.com/p/should-we-care-about-ai-risks). ai-risk-essay.html is only a redirect to it so old links keep working. The original PDF remains at assets/ai-risk-essay.pdf but is no longer linked.
