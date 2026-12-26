# Instructions for AI coding agents

This is ryanzhupiano.com, the website of classical pianist Ryan Zhu.

**Before doing anything, open and read `CLAUDE.md` in this folder.** It holds the full house rules, and they apply to every AI agent: where it says "Claude", read "you". This file adds what is not in `CLAUDE.md`. If the two ever differ, `CLAUDE.md` wins. When Ryan changes a house rule, update `CLAUDE.md`.

## Never do these
- Never commit or push to `main`. Pushing to `main` publishes the live site.
- Never merge a pull request unless Ryan says so for that pull request ("merge it" or "merge for me").
- Never delete or edit `CNAME`.
- Never submit the contact form, even in a test. It emails Ryan a real inquiry.
- Never invent biography, repertoire, awards, dates or quotes.
- Never add anything that needs a payment card, a subscription or a paid API.
- Never put passwords, tokens or keys in this repository, or ask Ryan to paste them in chat. The repository is public.

## Every change, step by step
1. Start a new branch from the latest `main`.
2. Make only the change Ryan asked for. If `style.css` or `site.js` changed, update the `?v=` label on every page.
3. Check it (see "Checking the site").
4. Commit, push the branch, and open a pull request into `main`.
   If you cannot open pull requests, give Ryan this link with the branch name filled in, and tell him to tap the green "Create pull request" button:
   `https://github.com/ryanzhu193/ryanzhupiano-site/compare/main...BRANCH-NAME?expand=1`
5. Send Ryan the pull request link, a phone-size screenshot, and one line on what changed. Then stop and wait for him.

## Working with Ryan
`CLAUDE.md` covers this in full. In addition:
- He wants to learn. With each step he does himself, add one line on why it is needed and how it works.

## Checking the site
There is no build step and no automated test suite. Run `python3 -m http.server` in this folder, then load all seven pages in a browser at phone (390 px) and desktop (1366 px) widths. Look for console errors, missing files, broken images and sideways scrolling, and check that the menu opens and that Escape closes it.

## Facts that are not obvious from the files
- **Hosting:** GitHub Pages publishes the top folder of `main`. The domain is registered at Squarespace, which does not host the site. DNS is finished.
- **Bio style:** third person, "Zhu" after the first paragraph, and the British spelling "semi-finalist". The About page carries the same text as the full media kit bio.
- **Media kit bios:** each comes as a PDF and a Word file. The word counts in titles and labels cover the body text only. Keep the existing file names when updating a bio, because presenters may already have the links; change only the "(N words)" labels.
- **Repertoire:** `repertoire.html` is the source. `Ryan-Zhu-Repertoire-List.pdf` and `.docx` are made from it and must match it exactly, so update all three together.
- **Site Studio:** Ryan also edits this site with his own app (`ryanzhu193/site-studio`), which opens pull requests from `studio/...` branches. Leave those alone unless he asks. The app reads the existing HTML structure and class names, so keep page structure stable, especially the performance and recording lists.
