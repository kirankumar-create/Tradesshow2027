# Trade Show Booking Status 2027

A web page for the PriceEasy trade show list. Anyone with the link can view it. Team members who connect GitHub can add, edit and delete shows, change each show's Team status, and click **Refresh** to have Claude re-check every show online — no new HTML files needed.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The page. You won't need to change it. |
| `data/shows.json` | The show list. The page reads it and saves back to it. |
| `scripts/refresh_shows.py` | The refresh job: checks each show online with Claude and updates `shows.json`. |
| `.github/workflows/refresh.yml` | Tells GitHub to run the refresh job when someone clicks **Refresh** or **Check**. A visible copy is in `setup/refresh.yml`. |
| `README.md` | This guide. |

## One-time setup (about 20 minutes)

### 1. Create the repository and upload the files
1. Sign in to GitHub and click **New repository**. Name it, for example `trade-shows`, and click **Create repository**.
2. Click **uploading an existing file**. Drag in `index.html`, `README.md`, the `data` folder and the `scripts` folder. Click **Commit changes**.
3. Add the refresh workflow. Folders starting with a dot are often hidden on your computer, so create it in GitHub instead:
   click **Add file → Create new file**, type the name `.github/workflows/refresh.yml`, paste in the contents of `setup/refresh.yml` from this folder (the same file as `.github/workflows/refresh.yml`, which your computer may hide), and click **Commit changes**. You don't need to upload the `setup` folder.

Check the repository now shows: `index.html`, `README.md`, `data/shows.json`, `scripts/refresh_shows.py` and `.github/workflows/refresh.yml`.

### 2. Turn on GitHub Pages
1. In the repository, go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*, **Branch** to `main` and folder `/ (root)`. Click **Save**.
3. After a minute or two the page is live at `https://<your-username>.github.io/trade-shows/`.

### 3. Add your Claude API key (for the Refresh button)
1. Go to the Claude Console at <https://platform.claude.com>, sign in, and add credit under **Billing** (the minimum purchase is $5).
2. Create an API key under **API keys** and copy it.
3. In the GitHub repository, go to **Settings → Secrets and variables → Actions → New repository secret**.
   **Name:** `ANTHROPIC_API_KEY`. **Secret:** paste the key. Click **Add secret**.

The key stays inside GitHub. It never appears on the website or in anyone's browser.

### 4. Create a token for each person who edits
1. In GitHub, open your profile picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. **Token name:** `trade-shows site`. **Expiration:** e.g. 90 days.
3. **Repository access:** *Only select repositories* → pick `trade-shows`.
4. **Repository permissions:**
   - **Contents:** *Read and write* (to add and edit shows)
   - **Actions:** *Read and write* (to run Refresh)
5. Click **Generate token** and copy it (it starts with `github_pat_`).

The person creating the token needs write access to the repository. To add teammates, go to **Settings → Collaborators → Add people**.

### 5. Connect the page
1. Open the live page and click **GitHub settings**.
2. Check the owner and repository, add your name, paste the token and click **Save and connect**.
3. The status next to the buttons changes to **Editing as …**.

The token is saved only in that browser. Repeat this on any other computer you use. **Remove token** clears it.

## Everyday use

- **Add a show:** click **+ Add show**, fill in the form (only name and dates are required), click **Save show**.
- **Edit or delete a show:** click **Edit** in the show's row. **Delete show** is at the bottom of the form.
- **Team status:** pick from the dropdown in the first column. It saves immediately.
- **Refresh all shows:** click **↻ Refresh all shows**. Claude searches the web for each show's 2027 dates, venue, whether exhibitor booking is open, the last date to book, booking link, cost and terms. A banner shows progress; you can close the page and come back.
- **Check one show:** click **Check** in that show's row (about a minute, a few cents).
- **See what changed:** the **Last refresh** box lists updated shows, shows that need review and any that failed. Each checked show says when it was checked, what was found and the sources, with an **Updated**, **Needs review** or **Check failed** tag. Use the **Any refresh result** filter to see just those.
- **Download:** **Download Excel** or **Download CSV** gives the current list, sorted by date.

### What the refresh changes, and what it never touches
- **It may update:** dates, start date, venue, booking status (Open now, Contact organiser, Not open yet, Closed), exhibitor booking, last date to book, booking link, cost, booking terms, size and audience.
- **It never changes:** Team status, next action, notes, fit, group, new or returning, and the 2026 show attended.
- **Shows you've booked** (booking status *Booked* or Team status *Booth Booked Done*) keep their booking status, exhibitor booking and last date.
- **Low-confidence results** aren't applied. The show is tagged **Needs review** with Claude's note, so you can check it and edit by hand.

Every change, including each refresh, is saved as a commit in the repository (for example `Refresh all shows: 47 checked, 9 updated, 1 failed`). To undo a refresh or any edit, open `data/shows.json` in GitHub, click **History**, and restore the earlier version.

## Cost

- **Claude API:** roughly $0.12–0.25 per show, so about $6–12 for a full refresh of 49 shows, depending on how much searching each show needs. The **Last refresh** box shows an estimate after each run, and the Claude Console shows actual spend.
- **GitHub:** free for public repositories. Private repositories use GitHub Actions minutes; a full refresh takes about 10–15 minutes.

## Optional: refresh automatically every week
In `.github/workflows/refresh.yml`, remove the `#` from the two `schedule` lines. It will then run every Monday at 9:00 IST as well as when you click the button.

## Good to know

- **Check before you pay.** The refresh reads public web pages and can be wrong or out of date. Treat it as a flag to look closer, and confirm on the organiser's site before booking.
- **Who can see it:** a GitHub Pages site is public to anyone with the link, even if the repository is private (private Pages needs GitHub Enterprise Cloud). Don't put anything in the list you wouldn't want outside the company.
- **Coming up, key findings, deadlines and competitor tables** aren't edited from the page or by the refresh. To change them, open `data/shows.json` in GitHub, click the pencil icon, edit the `upcoming` or `extras` section and commit.
- **Dropdown options** are the `teamStatuses` and `bookingStatuses` lists at the top of `data/shows.json`.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| "GitHub rejected the token" | Create a new token (step 4) and paste it in **GitHub settings**. |
| "Refresh job not found" | `.github/workflows/refresh.yml` is missing or in the wrong place. Redo step 1.3. |
| "Your token can't start the refresh" | Edit the token and give it **Actions: Read and write**. |
| "Refresh didn't finish" | Click the link in the banner to see the error on GitHub. Usually the `ANTHROPIC_API_KEY` secret is missing or out of credit. |
| The run fails with "Permission denied to github-actions[bot]" | Go to **Settings → Actions → General → Workflow permissions**, choose **Read and write permissions** and save. |
| Some shows show **Check failed** | Click **Check** on that show to try again. It's usually a temporary search or rate limit. |
