# ✨ Seu Momento — Plexo Viva

> Experiência web responsiva para apresentação de produtos e navegação por catálogo.

O **Seu Momento** foi convertido para uma arquitetura estática enxuta, adequada ao GitHub Pages e sem dependências de runtime desnecessárias. A prioridade é carregamento simples, compatibilidade com celular e manutenção fácil.

## ✨ Recursos

- página inicial responsiva;
- catálogo organizado;
- navegação otimizada para celular;
- SEO e metadados sociais;
- publicação automática pelo GitHub Pages;
- estrutura estática com superfície de ataque reduzida.

## 🛠️ Tecnologias

`HTML5` · `CSS3` · `JavaScript` · `GitHub Pages`

## 📁 Estrutura

- `index.html` — página inicial;
- `catalogo/index.html` — catálogo;
- `styles.css` — estilos compartilhados;
- `.github/workflows/pages.yml` — publicação automática;
- `.github/workflows/quality-check.yml` — validações de qualidade e segurança;
- `SECURITY.md` — política de segurança do repositório.

## 🧪 Desenvolvimento

O fluxo do projeto utiliza:

- `main` para a versão publicada;
- `dev` para alterações e testes;
- GitHub Actions para impedir a publicação acidental de arquivos locais/privados e verificar a estrutura mínima do site.

## 🧠 Arquitetura

A versão anterior dependia de um starter com runtime. Como o conteúdo atual não exige backend, o projeto foi simplificado para arquivos estáticos. Isso reduz complexidade, elimina dependências desnecessárias e torna a publicação mais previsível.

---

**Projeto desenvolvido como parte do portfólio de soluções da InfoTech.io.**
