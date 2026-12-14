# So you wanna get to know William? 💌

A small, single-page quiz to link from a dating profile. Visitors enter a name or alias, choose first-date ideas and conversation topics, and watch a short "analyzing compatibility" animation. Each submission becomes one row in a Google Sheet.

- `index.html`: the whole site, with no build step.
- `apps-script/Code.gs`: the receiver that writes answers to your Google Sheet.

## Setup

### 1. Create the Google Sheet and its receiver (about 5 min)

1. Go to https://sheets.new and name the sheet something like "Dating quiz answers".
2. In the sheet, open **Extensions → Apps Script**.
3. Delete what's in the editor, paste in all of `apps-script/Code.gs`, and click **Save** 💾.
4. Click **Deploy → New deployment**. Click the gear ⚙️ and choose **Web app**, then set:
   - **Execute as:** Me
   - **Who has access:** Anyone
5. Click **Deploy**, then **Authorize access**. Google warns that the app "isn't verified". That's expected, because you wrote it: click **Advanced → Go to (project name) → Allow**.
6. Copy the **Web app URL**. It ends in `/exec`.
7. Paste it between the quotes on this line in `index.html`:
   ```js
   const SUBMIT_URL = "";
   ```
   Opening that URL in a browser should show "The love database is open for business 💌".

A "Responses" tab with headers is created when the first answer arrives.

> If you edit `Code.gs` later, use **Deploy → Manage deployments → ✏️ Edit → Version: New version** so the URL stays the same.

### 2. Host it on GitHub Pages (about 2 min)

1. Push these files to your GitHub repo.
2. In the repo, go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, then branch `main` and folder `/ (root)`, and save.
3. After about a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

### 3. Add your custom domain (about 10 min, plus DNS wait)

1. Buy a domain (Cloudflare Registrar, Porkbun and Namecheap are all fine).
2. At the registrar, add DNS records:
   - **Apex domain** (`example.com`): four `A` records pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`. Also add a `CNAME` for `www` pointing to `<your-username>.github.io`.
   - **Or a subdomain** (`william.example.com`): one `CNAME` pointing to `<your-username>.github.io`.
3. In the repo, go to **Settings → Pages → Custom domain**, enter the domain and save. This adds a `CNAME` file to the repo.
4. Once the DNS check passes, tick **Enforce HTTPS**.

## Testing

Submit the quiz once yourself and check that a row shows up in the sheet. Delete the row afterwards.
