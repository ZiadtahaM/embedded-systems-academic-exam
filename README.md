<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1rHflFYx8SnOdJy75_BTro2n67XShNapY

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Deploy to Cloudflare Pages

This project is ready to be deployed to [Cloudflare Pages](https://pages.cloudflare.com/). You can deploy using a Git repository or the Wrangler CLI.

### Git-based Deployment (Continuous Deployment)

1.  **Push to Git:** Make sure your project is pushed to a GitHub or GitLab repository.
2.  **Create Cloudflare Pages Project:**
    *   Log in to the Cloudflare dashboard.
    *   Go to **Workers & Pages** > **Create application** > **Pages** > **Connect to Git**.
    *   Select the repository for this project.
3.  **Configure Build Settings:**
    *   **Build command:** `npm run build`
    *   **Build output directory:** `dist`
4.  **Deploy:** Click **Save and Deploy**. Cloudflare will automatically build and deploy your site.

### Wrangler CLI Deployment (Manual Deployment)

1.  **Install Wrangler:**
    ```bash
    npm install -g wrangler
    ```
2.  **Login to Cloudflare:**
    ```bash
    wrangler login
    ```
3.  **Build your project:**
    ```bash
    npm run build
    ```
4.  **Deploy:**
    ```bash
    npx wrangler pages deploy dist
    ```
