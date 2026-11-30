# Use Ama Ho Bhasa as the optional live-link landing page

The live link is optional. The Ama Ho Bhasa Blogger page can be the public landing page, but it must lead directly to a working prototype, not only a project description.

## Recommended route
1. Push this project to a public GitHub repository named `ho-voice-bridge`.
2. In GitHub repository Settings → Pages, select **GitHub Actions** and wait for the included `pages.yml` workflow to deploy the `web/` folder.
3. Copy the exact GitHub Pages deployment URL shown in the Actions/Pages screen.
4. Create a Blogger page on Ama Ho Bhasa titled **Ho-Voice-Bridge · Try the Prototype**.
5. Add a brief explanation and a clearly visible link to the deployed demo.
6. Use the Ama Ho Bhasa page URL as the optional live-link entry only if a visitor can reach the working app from it.

## Blogger page HTML starter
Replace `YOUR_GITHUB_PAGES_URL` with the exact URL returned by GitHub Pages. Do not submit the placeholder.

```html
<section style="max-width:900px;margin:auto;padding:18px;font-family:Arial,sans-serif">
  <h1>Ho-Voice-Bridge</h1>
  <p>Ho-first communication prototype with verified Ho phrase audio and supporting Indian-language text and voice tools.</p>
  <p><strong>Prototype note:</strong> This is an early-stage demonstration. Phrase coverage and speech support are limited and require community validation.</p>
  <p><a href="YOUR_GITHUB_PAGES_URL" target="_blank" rel="noopener">Open Ho-Voice-Bridge prototype</a></p>
</section>
```

The GitHub Pages deployment URL and the Blogger page URL are not created by this ZIP; they become available after you publish/configure the repository and Blogger page.
