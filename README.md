# UniFix - Central de Manutenção Predial

##  Descrição do Problema de Negócio
A infraestrutura predial sofre frequentemente com a lentidão na resolução de problemas físicos (lâmpadas queimadas, vazamentos, equipamentos defeituosos) e a falta de comunicação entre os usuários e a equipe de manutenção.

O **UniFix** é uma solução desenvolvida para centralizar o registro de ocorrências. A plataforma permite que alunos, professores e funcionários abram chamados e acompanhem o status de resolução em tempo real, enquanto a equipe técnica gerencia as demandas de forma ágil através de um painel exclusivo.

##  Integrantes da Equipe
1. José Ribamar Rodrigues Júnior
2. Lucimar Soares da Silva
3. Lázaro Vieira
4. Francisca Silva
5. Luiz César
6. Cleiton José

> **Nota de Contribuição:** Todos os integrantes acima participaram do desenvolvimento, revisão de acessibilidade e registro de commits no repositório.

##  Stack Tecnológica
- **Ambiente de Execução Local:** Node.js + Express
- **Frontend:** HTML5 Semântico (`lang="pt-BR"`), CSS3 (Unidades relativas `rem`/`em`, Variáveis CSS, Flexbox e Grid) e JavaScript Vanilla (ES6+).
- **Persistência de Dados Local:** `localStorage`
- **Comunicação em Tempo Real:** API Nativa `BroadcastChannel` (`unifix_realtime`)

---

##  Telas do Sistema e Itens de Acessibilidade Implementados (Unidade 5)

Toda a aplicação foi construída sobre uma estrutura semântica HTML5 (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), com atributo `lang="pt-BR"`, atualização dinâmica de `<title>` único por tela e uma região global de anúncios (`<div id="liveRegion" aria-live="polite" aria-atomic="true">`).

### 1. Tela Inicial (Dashboard e Painel de Acessibilidade)
* **Título Único e Hierarquia:** `<title>` exclusivo (*"Início — UniFix Central de Manutenção Predial"*), título principal único (`<h1>`) no cabeçalho e seções estruturadas com `<h2>` vinculadas via `aria-labelledby`.
* **Atalho de Navegação por Teclado:** Link de salto rápido (*"Pular para o conteúdo principal"* — `.skip-link`) como primeiro elemento focável da página e botão *"Focar conteúdo"* que direciona o foco programaticamente para `<main id="conteudo">`.
* **Controles Inclusivos com Estados ARIA:** Botões nativos (`<button>`) de **Alto Contraste** (relação de contraste mínima 4.5:1 / WCAG AA) e **Aumentar Texto** (escalonamento em unidades relativas `rem`/`em`) com atributo dinâmico `aria-pressed="true/false"` e retorno auditivo via `aria-live="polite"`.
* **Navegação Orientada e Ícones:** Menu principal (`<nav aria-label="Navegação principal">`) com indicação da aba ativa via `aria-current="page"`, indicadores `:focus-visible` nítidos e ícones decorativos ocultos de leitores de tela com `aria-hidden="true"`.

### 2. Tela de Abertura de Novo Chamado
* **Título Único:** `<title>` atualizado dinamicamente para *"Abrir Novo Chamado — UniFix"*.
* **Formulário 100% Rotulado:** Todos os campos (`<input id="title">`, `<select id="category">`, `<input id="location">`, `<select id="priority">`, `<textarea id="description">`) possuem etiquetas explícitas associadas via `<label for="...">` e validação nativa (`required`).
* **Operabilidade Total por Teclado:** Navegação sequencial lógica com `Tab` e `Shift + Tab`, seleção em listas com setas/Espaço e envio com `Enter`.
* **Feedback Não Bloqueante:** Ao registrar um chamado, o sistema anuncia a confirmação na região `aria-live="polite"` (*"Chamado número X criado com sucesso"*) sem utilizar `alert()` nativo que interrompe leitores de tela.

### 3. Tela Meus Chamados (Consulta e Filtros em Tempo Real)
* **Título Único:** `<title>` atualizado dinamicamente para *"Meus Chamados — UniFix"*.
* **Filtros Rotulados:** Campo de busca por texto (`#searchInput`) e seletores de *Status* (`#statusFilter`) e *Prioridade* (`#priorityFilter`) associados a `<label for="...">` descritivos.
* **Cards Semânticos e Contraste:** Cada ocorrência é renderizada dentro de um `<article class="ticket">` com título hierárquico em `<h3>`, badges de status/prioridade com contraste WCAG AA e botão nativo *"Ver detalhes"* equipado com `aria-expanded="false/true"`.

### 4. Tela Painel Técnico (Gerenciamento Operacional)
* **Título Único:** `<title>` atualizado dinamicamente para *"Painel Técnico — UniFix"*.
* **Associação Única de Controles:** Cada seletor de alteração de status possui um `<label for="status-{id}">` vinculado exclusivamente ao identificador daquele chamado.
* **Reatividade em Tempo Real (`BroadcastChannel`):** Mudanças de status realizadas nesta tela sincronizam instantaneamente com outras abas abertas e disparam avisos dinâmicos na região `aria-live="polite"` para usuários de leitores de tela.

### 5. Tela/Modal de Detalhes e Histórico do Chamado
* **Título Único e Semântica de Diálogo:** `<title>` atualizado para *"Detalhes do Chamado #ID — UniFix"* enquanto aberto, implementado com `role="dialog"`, `aria-modal="true"` e `aria-labelledby="modalTitle"`.
* **Gestão Completa de Foco:** Ao abrir, o foco do teclado é movido automaticamente para dentro do modal; possui retenção de foco (*focus trap*) com `Tab` / `Shift + Tab` e fechamento tanto pela tecla **`Esc`** quanto pelo botão `×` (`aria-label="Fechar janela"`), restaurando o foco exatamente ao botão que originou a abertura.

---

##  Validação Técnica (Lighthouse / axe DevTools)
- Páginas auditadas na aba **Accessibility** do **Google Lighthouse** (Chrome DevTools), validando contraste de cores (WCAG AA), associação de `<label>` em formulários, hierarquia de cabeçalhos e atributos WAI-ARIA sem erros críticos ou sérios.

---

##  Instruções de Instalação e Execução Local

**Pré-requisito:** Ter o [Node.js](https://nodejs.org/) instalado na máquina.

1. **Clonar o repositório público:**
   ```bash
   git clone [https://github.com/Lucimar02S/Central_de_Manutencao_Predial.git](https://github.com/Lucimar02S/Central_de_Manutencao_Predial.git)
   cd Central_de_Manutencao_Predial