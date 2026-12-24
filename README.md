# 🗂️ Claude Escritório

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Seu escritório no Claude](guia/assets/banner.jpg)](https://inematds.github.io/claude-escritorio/guia/)

## O que é

Um kit gratuito para usar o Claude como escritório: escrever documentos, montar apresentações, criar peças de design e, em alguns planos, painéis de dados e animações. Serve para quem trabalha sozinho ou em equipe pequena e cansou de explicar a marca e o negócio toda vez. O kit traz um modelo de "quem eu sou" para colar num Projeto do Claude, prompts prontos para cada ferramenta e um checklist do que tem em cada plano. Para usar, basta uma conta no Claude (a grátis já serve para Docs, Slides e Design) e um navegador.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/claude-escritorio/guia/**

## Quanto custa

O guia e o kit são gratuitos, e o kit não cobra por uso. Você precisa de uma conta no Claude: a grátis já serve para Docs, Slides e Design. Painéis pedem plano pago, e animações pedem plano Team ou Enterprise. Confira o preço no site oficial.

- **🧠 IA:** O Claude entrevista você, monta a marca e cria documentos, slides, peças, painéis e animações. Cada pedido gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** Nada para instalar nem rodar. O kit são textos para copiar e colar, e uma lista para conferir. Ler e preencher não gasta IA.
- **🔌 Serviço externo:** O kit não chama API. Só o painel pode usar, se você quiser, uma base de dados ou app conectado, que pode ter cobrança própria.

## O que vem no kit

Este kit serve para montar o seu escritório no Claude: você explica o negócio e a marca uma vez e usa isso em documentos, apresentações e peças de design. Para isso, você recebe:

**As peças principais**

- **[Modelo "quem eu sou"](kit/contexto/instrucoes-do-projeto.md)**: traz os campos sobre você, sua oferta, seus clientes e seu tom, para preencher e colar num Projeto do Claude.
- **[Prompt de entrevista](kit/prompts/01-entrevista-contexto.md)**: faz o Claude perguntar uma coisa por vez e escrever o texto "quem eu sou" com as suas respostas.
- **[Prompt da sua marca](kit/prompts/02-design-system.md)**: pede ao Claude um manual da marca, com cores, fontes e logo, a partir de um PDF, de prints do site ou do logo.
- **[Prompt de proposta em slides](kit/prompts/03-slides-proposta.md)**: transforma as anotações de uma reunião em proposta de até 10 slides e pede o seu OK antes de montar.
- **[Prompts de documentos](kit/prompts/04-docs-colega.md)**: ajudam a criar manuais e relatórios, pedir revisão do texto e organizar o plano da semana.
- **[Prompt de peças de design](kit/prompts/05-design-peca.md)**: pede três versões de um post, folheto ou página de venda com a sua marca, para você escolher uma.
- **[Prompts de painel e animação](kit/prompts/06-dashboard-numeros.md)**: ajudam a escolher números e montar um painel (planos pagos) ou uma animação curta (só Team e Enterprise).
- **[Prompts para reusar](kit/prompts/08-reusar-modelo.md)**: transformam uma peça aprovada em modelo escrito e pedem a próxima mudando só o que é novo.

**O que vem junto**

- **[Exemplo preenchido](kit/contexto/exemplo/instrucoes-clinica.md)**: mostra o modelo "quem eu sou" completo, com uma consultoria fictícia que atende clínicas.
- **[Ficha para conferir a marca](kit/design-system-modelo.md)**: lista cores, letras, logo e estilo de imagem, para você checar o que o Claude montou.
- **[Checklist dos planos](kit/checklist-planos.md)**: mostra o que cada plano do Claude tinha em 04/11/2026 e o que conferir antes de compartilhar uma peça.
- **[Kit em inglês e espanhol](kit/en)**: traz os mesmos modelos, prompts e checklist em inglês; a versão em espanhol fica numa pasta ao lado.

## O processo, do início ao fim

🧠 = você no Claude · ⚙️ = nada para rodar (é texto para copiar)

| # | Passo | O que fazer | Arquivo do kit |
|---|---|---|---|
| 1 | Contexto | Projetos › Novo projeto › cole as Instruções preenchidas (ou deixe o Claude te entrevistar) | `kit/contexto/instrucoes-do-projeto.md`, `kit/prompts/01-entrevista-contexto.md` |
| 2 | Marca | Anexe PDF da marca, prints do site ou o logo e peça o design system; confira as cores | `kit/prompts/02-design-system.md`, `kit/design-system-modelo.md` |
| 3 | Primeiro modelo | Faça a peça que você mais repete (proposta, documento, post, painel, animação) | `kit/prompts/03-slides-proposta.md`, `04-docs-colega.md`, `05-design-peca.md`, `06-dashboard-numeros.md`, `07-motion-explicativo.md` |
| 4 | Reusar | A peça aprovada vira "Modelo de …" no Projeto; as próximas saem dela | `kit/prompts/08-reusar-modelo.md` |
| — | Antes de compartilhar | Confira plano, números e com quem compartilha | `kit/checklist-planos.md` |

## O que tem em cada plano (04/11/2026)

Docs, Slides e Design: todos os planos, inclusive o grátis. Dashboards: beta, só planos pagos. Motion: beta, só Team e Enterprise. Fonte: [claude.com/features/artifacts](https://claude.com/features/artifacts).

## Licença

Conteúdo aberto do INEMA.CLUB — use, copie e adapte. https://inema.club
