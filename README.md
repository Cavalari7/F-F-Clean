# Site F F Clean – Higienização de Estofados

Site estático (HTML, CSS e JavaScript), sem build e sem dependências.

## Estrutura
- `index.html` – página completa
- `assets/` – vídeo do banner, logo e fotos

## Publicar no GitHub
1. Crie um repositório vazio em github.com/new (ex.: `ff-clean`).
2. Na pasta do site:
```
git init
git add .
git commit -m "Site F F Clean"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/ff-clean.git
git push -u origin main
```
(Ou arraste os arquivos pelo botão "uploading an existing file" no GitHub.)

## Publicar na Vercel
1. Entre em vercel.com com sua conta do GitHub.
2. Add New > Project > escolha o repositório `ff-clean` > Import.
3. Framework Preset: **Other**. Deixe Build Command e Output Directory vazios.
4. Clique em Deploy. O link `https://ff-clean.vercel.app` (ou similar) fica pronto em instantes.

## Formulário
O formulário monta a mensagem e abre o WhatsApp (44) 99153-4542 com os dados já preenchidos. Não precisa de servidor.
