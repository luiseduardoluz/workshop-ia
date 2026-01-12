# Codar com IA – Deck interativo

Este repositório contém um deck de slides interativo em HTML/CSS/JS para a palestra **"IA para Programadores: Como Codar 5–10x Mais Rápido na Era dos Desenvolvedores Aumentados"**.

- **Página principal**: `index.html`
- **Assets da palestra**: pasta `docs/`
  - `docs/conteudos/` – textos base dos slides em Markdown
  - `docs/images/` – imagens e vídeos usados no deck

---

## 📋 Resumo da Apresentação

### Tema Central
**"IA não substitui desenvolvedor. IA substitui desenvolvedor que não usa IA."**

A palestra aborda como desenvolvedores podem usar Inteligência Artificial para aumentar drasticamente sua produtividade, transformando-se de "executores de código" em "estrategistas e operadores de IA".

### Principais Tópicos

#### 🎯 Por que isso importa?
- Times menores, entregas maiores
- Mais projetos, menos tempo
- Pressão por qualidade + velocidade
- Mercado exigindo devs produtivos

#### 🤖 Modelos de IA e suas especialidades

**GPT-5.1 (OpenAI)**
- Foco: raciocínio profundo, arquitetura, refatoração grande
- Força: modo "Thinking"
- Ideal: planejamento e decisões difíceis

**Claude 4.5 (Anthropic)**
- Foco: entender projetos enormes
- Força: contexto gigante + precisão
- Ideal: review, PRs, análise de repositório

**Gemini 3 (Google)**
- Foco: multimodal + execução + UI
- Força: gerar, executar, depurar
- Ideal: protótipos rápidos, interfaces e automações

#### 🛠️ Ferramentas de Desenvolvimento

**GitHub Copilot** (~10–19 USD/mês)
- ✅ Prático, integrado, rápido
- ❌ Menos profundo em arquitetura
- Ideal: autocompletar + testes + PR

**Cursor** (~20 USD/mês)
- ✅ Editor AI-first, multi-modelo
- ❌ Requer adaptação
- Ideal: refatoração + múltiplos arquivos

**Windsurf** (~15 USD/mês)
- ✅ Agente que executa e corrige código
- ❌ Ainda em maturação
- Ideal: dev acelerado e debugging

**V0** (Freemium)
- ✅ UI gerada por IA (React, Tailwind, shadcn)
- ❌ Não serve para backend
- Ideal: front e protótipos

#### ⚖️ Prós e Contras

**PRÓS**
- ✔ Velocidade absurda
- ✔ Menos trabalho repetitivo
- ✔ Melhor documentação e testes
- ✔ Curva de aprendizado acelerada

**CONTRAS**
- ⚠ Pode errar com confiança
- ⚠ Pode gerar dívida técnica
- ⚠ Risco de dependência
- ⚠ Privacidade do código

#### 🏆 O Processo Vencedor

1. **Planejo** com GPT-5.1
2. **Codifico** no Cursor/Windsurf
3. **Testo** com IA
4. **Documentação** automática
5. **Review** com Claude 4.5
6. **Deploy** com confiança

#### 📁 Boas Práticas: Estrutura e Contexto

**A regra de ouro:** *"Quando você cria estrutura, a IA vira um desenvolvedor sênior. Quando você não cria, ela vira um estagiário perdido."*

- ✅ Criar `/docs` no projeto
- ✅ Definir regras de arquitetura
- ✅ Usar `.cursorrules` (o "System Prompt do Repositório")
- ✅ Especificar libs, padrões, estilos
- ✅ IA com contexto = IA precisa

#### 💡 Resultados Esperados

Um desenvolvedor "aumentado" consegue:
- Fechar sprint mais rápido
- Menos bugs em produção
- Menos burnout
- Mais entrega que concorrentes

### 🎬 Mensagem Final

**"A IA não tira seu lugar. Ela te leva pra outro patamar."**

A palestra encerra reforçando que a IA é um multiplicador de produtividade, não um substituto. Quem dominar IA agora, lidera depois.

---

**Palestrante:** Luís Luz — CTO, Especialista em IA Aplicada ao Desenvolvimento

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

