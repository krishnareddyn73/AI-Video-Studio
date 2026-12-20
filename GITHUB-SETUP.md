# Optional GitHub setup (private repository recommended)

1. Open this extracted folder in VS Code.
2. Keep original photos, videos, voice samples, account details and API keys outside your public Git repo. The starter `.gitignore` excludes typical media formats; verify `git status` before every commit.
3. Create a **private** GitHub repository named `chitti-krishna-ai-video-studio`.
4. In VS Code terminal:

```bash
git init
git add .
git commit -m "Initial Chitti Krishna AI video studio knowledge base"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/chitti-krishna-ai-video-studio.git
git push -u origin main
```

5. Replace `YOUR-USERNAME` with your account name; authenticate when prompted. Keep a private media backup separately.
6. Edit `.md` files normally; use commits to track characters, versions and prompt improvements.

Git LFS can store selected large files in a private repository if desired, but simple cloud storage is easier at first.
