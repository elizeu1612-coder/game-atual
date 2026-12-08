# Elemental Dungeon Survivors 3D — GitHub para APK

Projeto pronto para subir no GitHub e gerar o APK Android automaticamente via **GitHub Actions** + **Capacitor**.

## Como usar no GitHub

1. Crie um repositório no GitHub (ex.: `elemental-dungeon-survivors-3d`).
2. Extraia este `.zip` e envie todos os arquivos para a raiz do repositório (`main`).
3. Vá na aba **Actions** do seu repositório no GitHub e clique em **Run workflow** (ou faça um `push` na `main`).
4. Assim que o workflow terminar, baixe o artefato **`elemental-dungeon-survivors-debug-apk`** (`app-debug.apk`) e instale no seu Android.

## Estrutura incluída
- `www/index.html` — Jogo limpo (sem scripts de ambiente sandbox).
- `www/manifest.json` — Metadados de app / tela cheia.
- `capacitor.config.ts` & `package.json` — Configuração do Capacitor Android.
- `.github/workflows/build-apk.yml` — Pipeline automatizado para gerar o APK no GitHub.
