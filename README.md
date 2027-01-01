# FKP website

Source for https://www.frontlineknowledgeproject.org. A static site: HTML pages, an `assets` folder and `vercel.json`. No build step.

**This repo is the master copy.** The old design mockup is not kept in sync.

## How a change goes live

1. Pull the latest `main`.
2. Make your change on a new branch and push it. Vercel builds a preview.
3. Check the preview, then merge into `main`.
4. Vercel builds `main` but does **not** move the live domain.
5. In Vercel, open `fkp-website-preview` → **Deployments**, open the new build and check it at its own link.
6. To publish, choose **… → Promote** on that build.
7. Check the live site. Also confirm that **Settings → Environments → Production → Branch Tracking → Auto-assign Custom Production Domains** is still off.

Promoting publishes everything on `main` up to that build, so check all pending changes, not only your own.

Some `vercel.app` links can show a version before it is promoted. Don't put unapproved content on any branch.

## Who can deploy

The repo is private and the Vercel team is on the free Hobby plan, so only commits by the Vercel team owner are built. Collaborators' changes need the owner to commit them, or a Pro plan.

## Undoing a release

Use **Instant Rollback** in Vercel to return to the previous live version. Then recheck the auto-assign setting.

## Domain

Registered at Squarespace; DNS records point to Vercel. Keep the two `_vercel` TXT records. Leave the email (MX, SPF, DKIM) records alone.

## Before you publish

- Test the Donate button and progress bar.
- Keep the map credit on the About page, under "Where" (required by its CC BY 4.0 license).
- Get consent for new testimonials and permission for new photos.
