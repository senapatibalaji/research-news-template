# research-news on GitHub: your daily paper page, nothing to install

This template gives you your own copy of [research-news](https://github.com/senapatibalaji/research-news), run by GitHub every morning. It collects new papers from the journals and preprint servers you choose and ranks them for your research. The result is a web page you can open on any device and link from your own website.

Everything happens in your web browser. You need a free GitHub account, and nothing is installed on your computer.

## Set it up (about 5 minutes)

**1. Make your copy.** Click the green **Use this template** button at the top of this page, then **Create a new repository**.
- Give it a name, for example `research-news`.
- Choose **Public**. GitHub only publishes pages from public repositories on free accounts.
- Click **Create repository**.

**2. Switch on the web page.** In your new repository, go to **Settings → Pages**. Under **Build and deployment → Source**, choose **GitHub Actions**.

**3. Describe your research.** Open `config.yaml` and click the pencil icon to edit it:
- `my_research`: a few sentences about your work.
- `interests`: your topics and keywords. Each line has a weight: 5 for core topics, 3 for related ones, 1 for background words. The comments in the file explain the matching rules.
- `journals`: remove the ones you don't want. To add one, find its ISSN in its Crossref listing or with `research-news journals "name"` on a computer with research-news installed.
- `preprints`: arXiv categories, ESSOAr and EGUsphere.

Click **Commit changes**. This starts the first run.

**4. See your page.** The **Actions** tab shows the run, which takes about 3 minutes. Your page is then at:

```
https://<your-username>.github.io/<repository-name>/
```

From now on it updates by itself every morning.

## 5. AI summaries (optional)

Without AI, each paper shows the key sentence from its abstract. To get short AI-written summaries, a line on why each top pick matters to you, and a "Today in brief", choose one of these:

**Option A: your Claude subscription.** Needs a paid Claude plan (Pro, Max, Team or Enterprise); the Free plan doesn't include Claude Code.
1. On your own computer, with [Claude Code](https://claude.com/claude-code) installed, run `claude setup-token`. It opens your browser to approve, then prints a token. The token lasts one year.
2. In your repository, go to **Settings → Secrets and variables → Actions → New repository secret**. Name it `CLAUDE_CODE_OAUTH_TOKEN` and paste the token.
3. In `config.yaml`, set `provider: claude-code`.

**Option B: an Anthropic API key.** Pay per use; there is no free tier. Anthropic's documentation recommends this option for shared or organisation-wide use.
1. Create a key at [platform.claude.com/settings/keys](https://platform.claude.com/settings/keys).
2. Add it as a repository secret named `ANTHROPIC_API_KEY`.
3. In `config.yaml`, set `provider: anthropic-api`.

Secrets are never shown in your repository or on your page. If both secrets are set, the API key takes priority.

## Everyday things

- **Run it now:** go to **Actions → daily → Run workflow**.
- **Change the time:** edit `.github/workflows/daily.yml`, line `cron: "17 5 * * *"`. That means 05:17 UTC every day. GitHub uses UTC, and runs can start a little late at busy times.
- **Change topics or journals:** edit `config.yaml`. Saving it rebuilds today's page.
- **History:** every day's page stays in `reports/`, and the page links to earlier days. `data/` remembers which papers you have already seen.

## Put it on your own website

Link to your page, or embed it:

```html
<iframe src="https://<your-username>.github.io/<repository-name>/" style="width:100%;height:80vh;border:0" title="Research news"></iframe>
```

## Good to know

- **Public settings:** your page and your `config.yaml`, including your research description, are public in a public repository.
- **Automatic saves:** the daily saves are made by GitHub's own bot (`github-actions`), so it appears in your repository's history.
- **Schedule switch-off:** GitHub switches off scheduled runs in repositories with no activity for 60 days. The daily save counts as activity, so this normally doesn't happen. If it ever stops, the Actions tab has a button to switch it on again.
- **Missing abstracts:** some publishers ask GitHub's computers for a browser check. research-news respects that, so a few papers may show only their title.
- **Updates:** each run installs the latest research-news, so fixes reach your page automatically.

research-news is MIT-licensed. Full documentation: https://github.com/senapatibalaji/research-news
