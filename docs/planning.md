# Arquitetura e Planejamento - Plataforma Educacional Estática

## Stack Arquitetural Consolidada

| Camada | Responsabilidade | Tecnologias Definidas |
| --- | --- | --- |
| **Orquestração de Conteúdo** | Processamento de markdown, roteamento dinâmico e compilação de páginas HTML. | **Astro**. Focado em alta performance e pronto para acoplar componentes de diferentes frameworks no futuro. |
| **Padrão Textual** | Escrita das aulas, estruturação de tutoriais e formatação semântica do material didático. | **MDX**. Mantém o fluxo de escrita limpo e permite mesclar texto com interatividade futuramente. |
| **Estilização** | Design system, formatação tipográfica e responsividade visual. | **Tailwind CSS**. Uso do plugin `@tailwindcss/typography` para gerir o HTML gerado pelo MDX automaticamente. |
| **Empacotamento** | Isolamento do ambiente de execução e padronização para o deploy em qualquer servidor. | **Docker**. Build multi-stage garantindo uma imagem final extremamente leve e segura servida via **Nginx**. |
| **Integração Contínua (CI)** | Validação rigorosa de código e verificação de padrões nos arquivos de texto antes do merge. | **GitHub Actions**. Automação dos fluxos de ESLint, Prettier e verificação de sintaxe com `markdownlint`. |
| **Entrega Contínua (CD)** | Construção da imagem do projeto, tagueamento e versionamento seguro. | **GitHub Actions**. Deploy orquestrado enviando os artefatos diretamente e de forma automatizada para o **GHCR**. |

---

## Planejamento de Sprints (Checklist)

### Sprint 1 — Estrutura e Containerização

* [ ] Inicializar o projeto utilizando `create-astro` com o template mínimo.
* [ ] Instalar e configurar o Tailwind CSS nativamente no projeto.
* [ ] Configurar o arquivo `tsconfig.json` de forma estrita (`strict: true`) para manter a previsibilidade técnica.
* [ ] Escrever o `Dockerfile` com build multi-stage (Stage 1: Node Builder / Stage 2: Nginx Runner).
* [ ] Criar e configurar o arquivo `.dockerignore` para otimizar o tamanho do contexto da imagem.

### Sprint 2 — Motor de Renderização de Conteúdo

* [ ] Desenvolver o componente `BaseLayout.astro` contendo estrutura HTML, metadados de SEO, cabeçalho e rodapé.
* [ ] Instalar e configurar a integração oficial `@astrojs/mdx`.
* [ ] Configurar o plugin `@tailwindcss/typography` para gerenciar a estilização dos elementos HTML gerados.
* [ ] Implementar a lógica de roteamento dinâmico criando o arquivo `src/pages/[...slug].astro`.
* [ ] Escrever o primeiro arquivo MDX de teste para validar a injeção do texto no layout e a formatação tipográfica.

### Sprint 3 — Automação e Qualidade (CI)

* [ ] Integrar ESLint e Prettier ao repositório para garantir a consistência do código.
* [ ] Configurar a ferramenta `markdownlint` para padronizar os arquivos de texto e documentação didática.
* [ ] Criar o workflow YAML de Continuous Integration (CI) no GitHub Actions.
* [ ] Configurar a trigger do CI para rodar lint, formatação e o comando `npm run build` a cada Pull Request aberto contra a branch `main`.

### Sprint 4 — Pipeline de Entrega (CD)

* [ ] Criar o workflow YAML de Continuous Deployment (CD) no GitHub Actions condicionado apenas ao merge na branch `main`.
* [ ] Configurar a etapa de autenticação automatizada no GitHub Container Registry (GHCR) utilizando `secrets.GITHUB_TOKEN`.
* [ ] Adicionar os steps de build da imagem Docker diretamente nos runners do GitHub.
* [ ] Configurar o tagueamento automático (usando o SHA do commit e a tag `latest`).
* [ ] Validar o push final da imagem construída e tagueada para o GHCR.