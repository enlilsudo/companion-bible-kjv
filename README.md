# Companion Bible — Curso Gilead · Estudos Bíblicos

Site interativo e dinâmico em português dedicado ao estudo de ***The Companion Bible*** (baseada no texto da *King James Version / Authorized Version* de 1611) em diálogo com métodos contemporâneos de interpretação bíblica, desenvolvido para o **Curso Gilead**.

---

## Visão Geral

O projeto reúne, em uma única aplicação web estática (`HTML`, `CSS` e `JavaScript`), uma experiência visual inspirada em edições clássicas de estudo bíblico, com **fundo transparente de igreja medieval** ajustável e ferramentas interativas para leitura, análise estrutural e acompanhamento dos **66 livros da Bíblia**.

---

## Recursos Principais

- **Fundo de Igreja Medieval com Controle de Opacidade**: Alternância em tempo real entre os modos **Sutil**, **Visível** e **Oculto**, preservando a legibilidade do texto sobre a textura de pergaminho.
- **A Página de Margem Dupla e o Diálogo Crítico**: Exploração interativa das lentes interpretativas que combinam a análise textual, figuras de linguagem e estruturas simétricas da *Companion Bible* com abordagens histórico-críticas e literárias.
- **Passagens em Destaque com Comentário Marginal**:
  - Navegação por abas entre passagens selecionadas.
  - Exibição de estruturas literárias e quiásticas (com opção de ocultar/exibir).
  - Painel de comentário lateral com termos originais transliterados, notas marginais da *Companion Bible*, notas críticas de referência (*Cambridge Companion*) e perguntas norteadoras para discussão no **Curso Gilead**.
- **Catálogo Completo dos 66 Livros da Bíblia**:
  - Visualização da distribuição dos **1.189 capítulos** em **8 blocos canônicos**.
  - Busca por nome, tema ou abreviação.
  - Filtros por **Testamento**, **Divisão Canônica**, status de estudo (**Estudados**) e ordenação.
  - Ficha detalhada interativa para cada livro selecionado e contador de progresso (`0 / 66`).
- **Caderno de Estudos — Curso Gilead**:
  - Espaço para registrar observações pessoais sobre passagens, figuras de linguagem, contexto histórico e aplicações.
  - Persistência local no navegador (`localStorage`), com opção de limpar ou reiniciar o progresso.

---

## Estrutura da Aplicação

A página está organizada em cinco blocos principais:

1. **Frontispício e Métricas Canônicas**: Apresentação do projeto, menu de navegação, controle do fundo medieval e indicador de progresso de leitura.
2. **Método e Diálogo Crítico (`#secao-metodo`)**: Comparação interativa entre métodos interpretativos.
3. **Passagens em Destaque (`#secao-passagens`)**: Leitura comentada com aparato marginal e diagramas estruturais.
4. **Todos os 66 Livros (`#secao-livros`)**: Barra canônica, filtros avançados, grade completa de livros e painel de detalhes.
5. **Caderno de Estudos (`#secao-caderno`)**: Formulário e lista de anotações pessoais para o Curso Gilead.

---

## Tecnologias Utilizadas

- **HTML5 semântico** (arquivo único autocontido, sem necessidade de etapa de *build*).
- **CSS3 moderno** com variáveis de tema (*custom properties*), layout responsivo e estética editorial clássica.
- **JavaScript (Vanilla)** para filtragem, busca, navegação por abas, controle de estado e persistência via `localStorage`.
- **Tipografia e Ícones (CDN)**:
  - Fontes: `Cormorant Garamond` e `Crimson Pro` (Google Fonts).
  - Ícones: `Lucide` (`lucide.min.js`).

---

## Como Executar Localmente

Por ser uma aplicação estática em arquivo único, não requer instalação de dependências nem servidor de backend:

1. Clone ou baixe este repositório:
   ```bash
   git clone <url-do-seu-repositorio>
   ```
2. Renomeie o arquivo HTML principal para `index.html` (caso deseje publicar no GitHub Pages ou Vercel).
3. Abra o arquivo `index.html` diretamente no navegador ou utilize uma extensão como *Live Server* no VS Code.

### Publicação no GitHub Pages

1. Suba os arquivos `index.html` e `README.md` para a branch `main` do repositório.
2. Acesse **Settings → Pages** no GitHub.
3. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`.
4. Salve e aguarde alguns instantes para acessar o link publicado.

---

## Fontes de Referência

- *The Companion Bible* — Edição de estudo baseada no texto da *Authorized Version* (KJV) de 1611, com notas marginais, estruturas literárias e 198 apêndices.
- *The Cambridge Companion to Biblical Interpretation* (org. John Barton) — Panorama de métodos interpretativos (histórico-crítico, literário, sociológico, linguístico e teológico).

---

## Uso Educacional

Material desenvolvido como recurso de apoio para estudos bíblicos no **Curso Gilead**.
