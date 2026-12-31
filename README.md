# ashapradeep.com

Asha Pradeep's portfolio, hosted free on GitHub Pages. Asha edits it with forms at [app.pagescms.org](https://app.pagescms.org), so she never needs GitHub or code.

## Set it up (once)

### 1. Put it on GitHub

Create a **public** repository, then from this folder:

```
git init -b main
git add -A
git commit -m "Portfolio site"
git remote add origin https://github.com/<username>/<repository>.git
git push -u origin main
```

Use git rather than dragging files into the browser: `.pages.yml` is a hidden file and is easy to miss. Asha's editing screens depend on it.

In **Settings > Pages > Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`. The site appears at `https://<username>.github.io/<repository>/`.

### 2. Connect ashapradeep.com

1. In **Settings > Pages > Custom domain**, enter `ashapradeep.com` and save. Do this before changing DNS. GitHub adds a `CNAME` file: leave it there, and run `git pull` before your next push.
2. Where the domain was bought, remove the default or parking records for `@` and `www`, and add:

| Type | Name | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | `<username>.github.io` |

   Leave MX and TXT records alone: they are for email and verification.

3. Tick **Enforce HTTPS** when it becomes available, which can take up to 24 hours.

### 3. Give Asha access

1. Sign in at [app.pagescms.org](https://app.pagescms.org) with GitHub and install its GitHub App on this repository only.
2. Open the project. You should see Home page intro, Work history, Portfolio projects, Tools, and Contact and resume.
3. Make a small test edit, save, and check that the site updates.
4. Go to **Collaborators > Invite collaborator** and enter Asha's email. She must sign in with that same address.

## Where things are

| What | Where |
| --- | --- |
| Text Asha edits | `_data/*.yml` and `_projects/*.md` |
| Pictures and PDFs she uploads | `assets/uploads/` |
| Her editing screens | `.pages.yml` |
| Page design | `index.html`, `_layouts/`, `_includes/`, `assets/style.css` |
| Picture shown when the link is shared | `assets/img/social-card.png` (not editable in the forms) |

If you add a field, add it to both `.pages.yml` and the page that shows it.

**Undo a change:** every save is a commit, so use `git revert <commit>` and push.

**Preview locally:** `jekyll serve`.

## Credits

Fonts: Fraunces and Public Sans, both under the SIL Open Font License (see `assets/fonts/`).
