FKP website: handoff notes

What's in the zip: a static site (5 HTML pages, an assets folder, vercel.json). No build step. index.html is the home page.

To publish

Save a copy of the current site (or note the current deployment) so you can roll back.
Put the unzipped contents at the root of the project that serves www.frontlineknowledgeproject.org. That site is currently served by Vercel. If it deploys from a Git repository, replace the old files there and push.
Check the preview deployment before promoting it to production.

Check after publishing

All pages and tabs load, on desktop and phone.
The Donate button and the Zeffy progress bar work.
Old links (team, vision, partners, resources) redirect. These redirects work on Vercel only.
The new donate.html and research.html replace the current pages of the same name. Compare first so nothing needed is lost.

Differences from the preview: the "noindex" tag is removed, so search engines can list the site.

Keep: the small map credit on the Research page (required by its CC BY 4.0 license).
