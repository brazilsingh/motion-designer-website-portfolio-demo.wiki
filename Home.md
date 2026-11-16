Welcome to the wiki for the **Motion Designer Portfolio Template**: a free, animated portfolio website for video editors, motion designers and 3D artists.

**[Live demo](https://brazilsingh.github.io/motion-designer-website-portfolio-demo/)** · [README](https://github.com/brazilsingh/motion-designer-website-portfolio-demo#readme) · [AI prompts](https://github.com/brazilsingh/motion-designer-website-portfolio-demo/blob/main/PROMPTS.md) · [Ask a question](https://github.com/brazilsingh/motion-designer-website-portfolio-demo/discussions)

## Quick start

1. Click **Use this template** on the repo page.
2. Change the content: type `/clone` in Claude Code, paste the README prompt into any AI agent, or edit `CONTENT` in `script.js` by hand.
3. Turn on **Settings → Pages → Deploy from branch → main / root**. Your site goes live at `https://<username>.github.io/<repo>/`.

## FAQ

**Do I need to know how to code?**
No. An AI agent can do all the edits for you; it asks for your details first. By hand, you only edit text inside quotes in `script.js`.

**Does it cost anything?**
No. The template is MIT-licensed and GitHub Pages hosting is free. You don't need a domain.

**Can I use Vimeo or Instagram videos?**
The work rails read YouTube links, because the thumbnails load from YouTube. Other platforms aren't supported yet. Upvote or build it in the issues.

**My photos look wrong in the reveal effect.**
Both photos must be the same size (1000×1000 works) and framed the same way, with a transparent background. Only the reveal version should differ.

**I changed the content but Google shows the old text.**
Make sure the `SEO` block and the `data-c` text in `index.html` match your new `CONTENT`. Then give Google a few days to re-crawl.

**How do I remove the demo personas?**
Delete `demos.js`, its `<script>` tag in `index.html`, and the `assets/demos/` folder.

**I changed the site but still see the old version.**
GitHub Pages lets browsers keep files for up to 10 minutes. Press Ctrl+Shift+R (Cmd+Shift+R on Mac).

**Can I use it for clients?**
Yes, the code is MIT. Keep the licence notices, and replace the photos and personal details.

## Show your site

Built your portfolio with this? [Add it to the showcase](https://github.com/brazilsingh/motion-designer-website-portfolio-demo/issues/new?template=showcase.yml).