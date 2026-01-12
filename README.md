## Codar com IA – Deck interativo

Este repositório contém um deck de slides interativo em HTML/CSS/JS para a palestra **“Codar com IA – Pense como um arquiteto, produza como um time inteiro”**.

- **Página principal**: `index.html`
- **Assets da palestra**: pasta `docs/`
  - `docs/conteudos/` – textos base dos slides em Markdown
  - `docs/images/` – imagens e vídeos usados no deck

---

## Estrutura de pastas

- `index.html` – aplicação de slides (single page)
- `docs/conteudos/`
  - `01-visao-geral-palestra.md`
  - `02-notas-rapidas.md`
  - `03-estrutura-diretorios-ia-1.md`
  - `04-estrutura-diretorios-ia-2.md`
- `docs/images/`
  - `antes-depois.png`
  - `claude.jpg`
  - `copilot.webp`
  - `cursor.webp`
  - `foto_luis.jpeg`
  - `Gemini_Generated_Image_69c7hu69c7hu69c7.png`
  - `hero-animation-lg.mp4`
  - `inicial.mp4`
  - `luis2.png`
  - `maxresdefault.jpg`
  - `openai.png`
  - `simple-ai-pulse.webm`
  - `vibe-coding-meme.jpeg`

Os paths dentro de `index.html` já apontam para esses arquivos usando caminhos relativos, compatíveis com GitHub Pages.

---

## Publicando no GitHub Pages

### Opção 1: Deploy Automático com CI/CD (Recomendado)

O projeto já está configurado com GitHub Actions para deploy automático:

1. **Crie o repositório no GitHub**
   - Nome sugerido: `codar-com-ia` (ou o nome que preferir).
   - Faça push de todos os arquivos deste diretório para o repositório.

2. **Ative o GitHub Pages**
   - Vá em **Settings → Pages** no repositório.
   - Em **Source**, selecione:
     - **Source**: `GitHub Actions`
   - Salve.

3. **Deploy automático**
   - A cada push na branch `main` ou `master`, o GitHub Actions fará o deploy automaticamente.
   - Você pode acompanhar o progresso em **Actions** no repositório.

4. **Acesse a página**
   - A URL ficará no formato: `https://SEU_USUARIO.github.io/NOME_DO_REPOSITORIO/`
   - O GitHub Pages servirá automaticamente o `index.html` da raiz, carregando as imagens e vídeos da pasta `docs/`.

### Opção 2: Deploy Manual

Se preferir fazer deploy manual:

1. **Crie o repositório no GitHub**
   - Faça push de todos os arquivos deste diretório para o repositório.

2. **Ative o GitHub Pages**
   - Vá em **Settings → Pages** no repositório.
   - Em **Source**, selecione:
     - **Branch**: `main` (ou `master`, conforme seu repositório)
     - **Folder**: `/ (root)`
   - Salve.

Não é necessário nenhum build ou backend – é um site totalmente estático, pronto para GitHub Pages.

---

## Como usar o deck na palestra

- Abra a URL publicada (ou o arquivo `index.html` localmente).
- Use as teclas **← / →** ou **Espaço** para navegar entre os slides.
- Em telas grandes, use **F11** para modo tela cheia.

---

## Observações

- Todas as referências de conteúdo estão focadas em **IA aplicada ao desenvolvimento**.
- Pastas e nomes de arquivos foram organizados e padronizados para facilitar manutenção e publicação estática.

