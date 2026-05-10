# Deva Harsha Pathapati Portfolio

Professional software engineering portfolio site created from `DevaHarsha_Resume.docx`.

## Files

- `index.html` - portfolio content and page structure
- `styles.css` - responsive professional portfolio styling
- `script.js` - mobile navigation and neural network canvas animation
- `assets/deva-suite.png` - professional suit portrait used in the portfolio hero
- `assets/profile-source.jpeg` - original profile photo source
- `assets/profile-polished-local.jpg` - locally cropped/enhanced profile version
- `assets/DevaHarsha_Resume.docx` - downloadable DOCX resume
- `assets/DevaHarsha_Resume.pdf` - downloadable PDF resume
- `image-edit-prompt.md` - prompt for generating a professional suit portrait with AI image editing

## Preview Locally

Open `index.html` in a browser, or run a quick local server:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Keep It In Git

If Git reports a safe-directory warning because this workspace sits inside `Documents`, run this once:

```bash
git config --global --add safe.directory C:/Users/patha/Documents
```

Initialize the repository:

```bash
git init
git add index.html styles.css script.js README.md assets/DevaHarsha_Resume.docx assets/DevaHarsha_Resume.pdf
git commit -m "Create AI themed portfolio site"
```

Create a new GitHub repository named something like `deva-harsha-portfolio`, then connect and push:

```bash
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/deva-harsha-portfolio.git
git push -u origin main
```

## Publish With GitHub Pages

1. Open the repository on GitHub.
2. Go to `Settings` > `Pages`.
3. Under `Build and deployment`, select `Deploy from a branch`.
4. Choose branch `main` and folder `/ (root)`.
5. Save.

Your portfolio will publish at:

```text
https://YOUR_USERNAME.github.io/deva-harsha-portfolio/
```

## Personalize Before Publishing

- LinkedIn is connected to `https://www.linkedin.com/in/deva-pathapati-758642191/`.
- The portfolio includes 4 professional project case studies: e-commerce modernization, digital banking services, AI-assisted observability/security automation, and Node.js to Rust GraphQL API migration.
- The technical stack includes Rust, Node.js, GraphQL schema design, resolvers, contract validation, API parity checks, and migration engineering skills for the fourth project.
- Update project details if you want to add specific screenshots, GitHub links, or live demo links.
- Replace the resume files in `assets/` whenever you update your resume, then commit and push again:

```bash
git add assets/DevaHarsha_Resume.docx assets/DevaHarsha_Resume.pdf
git commit -m "Update resume"
git push
```
