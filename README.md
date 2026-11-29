# Aimee Gao · Portfolio & AI Fieldnotes

A bilingual AI reading notebook in a plain, single-column layout: a README-style home page (who I am, what each note contains, the note list by topic, recent updates), one page per note, and GitHub Discussions comments. No web fonts or UI framework; dark mode follows the system setting.

Portfolio: https://aimee-rh.github.io/

AI Fieldnotes: https://aimee-rh.github.io/fieldnotes/ (English, default) · https://aimee-rh.github.io/fieldnotes/cn/ (中文). The language switch links to the matching article. The former /fieldnotes/en/ namespace and original root-level article/editor routes redirect to the new routes. Previously shared /fieldnotes/read/ links now show the English version; switch to 中文 (CN) for the same article in Chinese. Old RSS subscriptions continue working.

## Local preview

Python 3.9+ is the only build dependency. No API key or package installation is required.

```sh
python3 -m unittest discover -s tests -v
python3 -m http.server 8765 --directory _site --bind 127.0.0.1
```

Open http://127.0.0.1:8765/ for the portfolio, or `/fieldnotes/` and `/fieldnotes/cn/` for the notebook.

## Add a daily reading note

The archive was backfilled on November 25, 2026: 87 unique readings from 29 completed digest editions, spanning October 26–November 24, including both October 26 editions. Chinese summaries were migrated from the earlier digests and English summaries were added. Original publication dates and curation dates remain distinct; gaps without a completed digest were not filled with invented entries. Existing article IDs and author-written notes were preserved.

Add an object to `content/articles.json`, following the existing schema. Each note needs a stable unique `id`, an edition date (`issue`), the original publication date (`published`), a direct HTTPS source link, and complete Chinese/English text. Do not change existing IDs: links, comments, and scratchpads use them.

Run the tests and commit to `main`. GitHub Actions builds and deploys automatically. `_site/` is generated and is not committed.

### Editorial rules

- Read original sources, distinguish author claims from evidence and interpretation, and retain limitations.
- Summaries are AI-assisted and explicitly labeled. Never fabricate personal opinions, reading progress, experiments, or results for Aimee.
- Curated dates and original publication dates are separate.
- Link to original articles; do not republish copyrighted full text.
- Preserve any author-written text in `content/notes/` when adding daily content.
- Avoid duplicate original-source URLs within the same week.

## Add your own margin notes

Click **Edit note (author)** on an article to open `/fieldnotes/editor/?article=<id>` (or `/fieldnotes/cn/editor/` for Chinese). The editor supports Chinese and English notes, a plain-text preview, browser-local text drafts, downloads, and switching between all articles without reconnecting.

### Connect once per editor tab

1. Follow the editor’s token-creation link while signed in to `aimee-RH`.
2. Choose **Only select repositories → aimee-RH.github.io** and **Contents → Read and write**. The link pre-fills the owner, permission, and a 30-day expiration; repository selection must be done manually on GitHub.
3. Paste the fine-grained token into the editor and connect. Do not paste it into chat or commit it. The token has repository-wide Contents permissions; the editor itself limits writes to `content/notes/<id>.json`. See [GitHub’s token guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).

This is a token-based connection, not an OAuth login. No authentication service is required. Credentials go only to `api.github.com`, stay in the editor tab’s memory, and are cleared on disconnect or page exit; they are never saved in localStorage, URLs, logs, or source files. Keep the same editor tab open to edit several articles. It loads no third-party scripts and uses a restrictive content-security policy. Text drafts, including both languages and their original base versions, are stored only in this browser until explicitly published.

The editor checks the authenticated numeric GitHub user ID against `site.json` and requires the configured repository’s owner and push permission. GitHub enforces the token’s actual write permissions. It reads the latest file before saving, merges changes to different languages, preserves unrelated JSON fields, and stops on competing same-language edits or a changed file SHA. Conflicts and network failures retain the draft. **Save and publish** creates a GitHub commit that triggers the Pages workflow; a confirmed commit is distinguished from a completed deployment, with a publication-status link shown after saving.

You can also edit `content/notes/<article-id>.json` on GitHub. It appears under “My take / 我的旁注” on the note page:

```json
{"zh": "你的中文观点。\n\n另一个段落。", "en": "Your English reflection.\n\nAnother paragraph."}
```

Commit to publish. Empty fields deliberately show that no personal note has been written. They are never filled with AI-generated opinions presented as yours. Never put private material in this public repository.

Editor tests: `node --test tests/note-store.test.mjs`. Publication tests also verify both editor languages, article selection links, and isolation from comment scripts.

## Comments with giscus

1. Enable Discussions in the repository (Settings → General).
2. Install https://github.com/apps/giscus for this repository only.
3. Configure https://giscus.app/ with `aimee-RH/aimee-RH.github.io` and a public Discussion category.
4. The repository ID and category ID are already in `site.json`. After installing the app, set `giscus.enabled` to `true`.

Use `mapping: specific` and the stable term `fieldnotes/<article-id>` (already implemented) so Chinese and English versions share one discussion. Until the IDs are configured, pages show an honest link to Discussions rather than a broken embed.

Visitors sign in to GitHub to comment. Comments, replies, reactions, and moderation live in GitHub Discussions. No personal access token belongs in browser code.

## Deployment

In repository Settings → Pages, select **GitHub Actions**. The workflow validates content, checks internal links, builds both languages, uploads `_site/`, and deploys to GitHub Pages. An action failure leaves the previously deployed version intact.

## Daily automation handoff

The existing AI digest automation can append bilingual summaries to `content/articles.json`, create empty per-article margin-note files, run tests, and push a commit. It must never overwrite Aimee’s notes or publish local scratchpads. Publication is complete only after the GitHub Actions deployment succeeds.

RSS: `/fieldnotes/feed.xml` (legacy `/feed.xml` also supported) · Sitemap: `/sitemap.xml`
