# Heramb Bhogate – Portfolio Website

Static one-page portfolio (HTML + CSS + a little JavaScript). No build step, no dependencies.

```
.
├── public/                  <- the site (this folder is what gets deployed)
│   ├── index.html
│   ├── 404.html
│   ├── robots.txt
│   ├── _headers             <- Cloudflare security + cache headers
│   └── assets/
│       ├── profile.jpg
│       └── Heramb_Bhogate_Resume.pdf
├── .gitignore
└── README.md
```

## 1. Put it on GitHub

1. Create an empty repository at <https://repo.new> (for example `portfolio`). Leave "Add a README" unticked.
2. In this folder run:

```bash
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/<your-username>/portfolio.git
git push -u origin main
```

## 2. Deploy on Cloudflare Pages

1. Open the Cloudflare dashboard and go to **Workers & Pages**.
2. Click **Create application**, then use the **Pages** link at the bottom, and choose **Import an existing Git repository**.
3. Authorise GitHub, select the repository and click **Begin setup**.
4. Use these settings:

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Framework preset | None |
| Build command | `exit 0` |
| Build output directory | `public` |

5. Click **Save and Deploy**. The site goes live at `https://<project-name>.pages.dev`.

Every `git push` to `main` redeploys automatically. Pull requests get their own preview URL.

### Custom domain (optional)
In the Pages project open **Custom domains**, then **Set up a custom domain**, and follow the DNS steps.

## Updating content

- **Text and sections:** edit `public/index.html`.
- **Photo:** replace `public/assets/profile.jpg` (square, face centred, about 540 x 540 px works well).
- **Resume download:** replace `public/assets/Heramb_Bhogate_Resume.pdf` and keep the same file name.

## Preview locally

```bash
cd public
python3 -m http.server 8000
```
Then open <http://localhost:8000>.
