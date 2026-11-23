# Site do Sport Club Internacional — Lab CI/CD

Projeto do laboratório **GitHub Actions + Cloudflare Pages**.

- `index.html`: site (Títulos, Estatísticas, História, Ídolos, Beira-Rio)
- `.github/workflows/ci.yml`: pipeline (Setup → Validação → Build → Deploy)

## Como usar
```
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/SEU-USUARIO/meu-site-devops.git
git branch -M main
git push -u origin main
```
No Cloudflare Pages: Connect to Git → Framework preset: None → Build command: (vazio) → Build output directory: `/`
