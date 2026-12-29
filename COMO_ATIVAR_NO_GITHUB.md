# Como Ativar seu Novo Perfil do GitHub (com a Animação da Cobrinha)

Esta pasta (`c:\PROJETOS\ws-fullstack\rvn-sh`) contém o seu novo Profile README minimalista + a GitHub Action que gera automaticamente a animação da cobrinha comendo o seu gráfico de contribuições.

## Passo a passo (2 minutos)

1. **Crie o repositório especial no GitHub:**
   - Acesse [https://github.com/new](https://github.com/new)
   - Em **Repository name**, digite exatamente **`rvn-sh`** (o GitHub vai mostrar um aviso verde dizendo que é um repositório especial de perfil!).
   - Deixe como **Public** e clique em **Create repository** (sem inicializar com README).

2. **Envie os arquivos desta pasta para o GitHub:**
   ```powershell
   cd c:\PROJETOS\ws-fullstack\rvn-sh
   git init
   git add .
   git commit -m "feat: adiciona profile readme minimalista e snake animation"
   git branch -M main
   git remote add origin https://github.com/rvn-sh/rvn-sh.git
   git push -u origin main
   ```

3. **Libere permissão da Action para gerar a cobrinha:**
   - No repositório `rvn-sh/rvn-sh`, vá em **Settings → Actions → General → Workflow permissions**.
   - Marque **Read and write permissions** e clique em **Save**.
   - Vá na aba **Actions**, clique em **Generate Contribution Snake** → **Run workflow** → **Run workflow**.
   - Em ~30 segundos a branch `output` será criada automaticamente e a cobrinha animada já aparece no seu perfil (e atualiza sozinha todo dia!).

4. **Troque o link do portfólio no `README.md`:**
   - Assim que publicar o portfólio na Cloudflare Pages, substitua `https://SEU-PORTFOLIO.pages.dev` pela sua URL real em `README.md` e faça `git push`.

5. **Ajustes rápidos no perfil (`github.com/rvn-sh` → Edit profile):**
   - **Name:** `Rian Fernandes` *(ou `Rian · rvn`)*
   - **Bio:** `back-end & sistemas · java, spring boot, sql, python · ciência da computação`
   - **Location:** `Brumado, BA`
   - **Website:** sua URL da Cloudflare Pages
   - **Fixar (Pin) os melhores repositórios públicos:** `spring-enterprise-sandbox`, `ClearOps`, `PicPay-Simplificado`, `shorturl`, `spring-webflux` e `portfolio` (adicionando uma descrição de 1 linha em cada um).
