# Elite Regent Technologies — Website Package (v2)

Ready-to-upload static site folder for **GitHub Pages** (`eliteregent.com`) with the zero-setup `mailto:` callback button wired in.

## Folder Structure
- `index.html` — Single-file responsive landing page (dark mode, inline RE shield logo, services, offers, and interactive walkthrough/savings estimator with pre-filled `mailto:` email launch).
- `assets/` — Place your logo PNG (`logo.png`) and hardware banner images here if you want to reference external photos later.

## Quick Note Before Uploading
Open `index.html` in a text editor and check line ~298:
`const LEAD_EMAIL = "info@eliteregent.com";`
Change it to your exact Google Workspace email address if you use a different inbox.

## How to Upload to GitHub Pages
1. Extract this ZIP folder.
2. Open your GitHub repository and click **Add file > Upload files**.
3. Drag `index.html` (and the `assets/` folder if you add images) into the repository root and click **Commit changes**.
4. Go to **Settings > Pages**, choose your default branch (`main`) and `/ (root)`, then click **Save**.
5. Point your `eliteregent.com` DNS records on Namecheap to GitHub Pages and enable **Enforce HTTPS** once provisioned.
