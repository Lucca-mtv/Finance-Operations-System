# Finance Operations System — Roadmap

> Guia de construção do projeto. Escrito para quem está aprendendo a programar e nunca
> trabalhou com banco de dados. Leia as seções 1 a 6 antes de escrever a primeira linha
> de código; depois siga as fases na ordem.

---

## 1. O que é o projeto

Um sistema de controle de finanças pessoais, usado por **duas pessoas**, com arquitetura
**multiusuário** desde o início. Cada pessoa tem sua conta e vê apenas os próprios dados.

O sistema precisa responder, no fim, a perguntas como:

- Quanto eu tenho hoje, somando todas as contas?
- Quanto gastei este mês, e em quê?
- Quanto da minha fatura do cartão já está comprometida?
- Estou dentro do orçamento que defini para alimentação?
- Quanto falta para minha meta de reserva de emergência?

---

## 2. Stack e versões

| Camada | Escolha | Observação |
|---|---|---|
| Back-end | **AdonisJS 7** | Lançado em fev/2026. Requer Node 24+ |
| ORM | **Lucid** | Vem com o Adonis |
| Validação | **VineJS** | Vem com o Adonis |
| Banco | **PostgreSQL** | Via Docker em desenvolvimento |
| Front-end | **React + TypeScript** | Criado com Vite |
| Navegação | **React Router** | |
| Dados do servidor | **TanStack Query** | Não use `useEffect` + `fetch` |
| Estilo | **Tailwind CSS** | |
| Formulários | **React Hook Form + Zod** | |

**Atenção com tutoriais:** a maioria do conteúdo de AdonisJS no YouTube e em blogs é da
versão 5 ou 6. A v7 é um upgrade incremental sobre a v6, mas a v5 é bem diferente.
Sempre confira a versão antes de seguir um tutorial, e prefira a
[documentação oficial](https://docs.adonisjs.com).

Bibliotecas que **não** entram agora: Redux, Zustand, Recharts, shadcn/ui, Docker em
produção, microsserviços, GraphQL. Adicione uma biblioteca quando sentir a dor que ela
resolve, nunca antes.

---

## 3. A realidade do Open Finance

Esta seção existe para você não perder tempo com um caminho fechado.

**Você não pode se conectar ao Open Finance Brasil diretamente.** Ser participante exige
ser instituição autorizada pelo Banco Central, registrada no Diretório de Participantes,
com certificados próprios, mTLS e conformidade FAPI. É barreira regulatória, não técnica.

Os agregadores (Pluggy, Belvo) são participantes regulados que revendem acesso via uma API
única. Os números:

| Caminho | Custo | Dados |
|---|---|---|
| Pluggy **sandbox** | Grátis, sem prazo | Simulados |
| Pluggy **produção** | 15 dias grátis, depois **a partir de R$ 2.500/mês** | Reais |
| Belvo sandbox | Grátis (só avaliação) | Simulados |
| **Exportar OFX/CSV** do internet banking | Grátis | **Reais** |

### Decisão do projeto

- **Dados reais → importação de OFX/CSV** (Fase 5). É assim que vocês dois vão usar o
  sistema de verdade.
- **Open Finance → sandbox do Pluggy** (Fase 8), como aprendizado de OAuth, webhooks e
  consentimento.

Isso não é um plano B. O trabalho da Fase 5 (parsing, deduplicação, idempotência) é
exatamente o mesmo que o Open Finance exige — você aprende a parte difícil de graça.

---

## 4. Conceitos que você precisa entender antes da Fase 1

Você nunca fez CRUD com banco de dados, então estes termos vão aparecer em todas as fases.
Não precisa decorar; precisa reconhecer.

**CRUD** — as quatro operações básicas sobre um dado: *Create*, *Read*, *Update*, *Delete*.
Criar, ler, atualizar, apagar.

**Tabela, linha, coluna** — um banco relacional é um conjunto de tabelas. Uma tabela
`accounts` tem colunas (`id`, `name`, `balance`) e cada conta cadastrada é uma linha.

**Migration** — um arquivo de código que descreve uma mudança no banco ("crie a tabela
`accounts` com estas colunas"). Em vez de criar tabelas clicando num programa, você escreve
migrations. Vantagem: o histórico do banco fica versionado no Git junto com o código, e
você consegue recriar o banco inteiro do zero num comando. Toda alteração de estrutura é
uma migration nova — você nunca edita uma migration que já rodou.

**Model** — uma classe no código que representa uma tabela. O model `Account` conversa com
a tabela `accounts`. É por ele que você lê e grava dados.

**ORM** — a ferramenta que faz a ponte entre seus models e o SQL do banco. No Adonis é o
Lucid. Você escreve `Account.all()` e ele gera `SELECT * FROM accounts`.

**Chave primária (PK)** — a coluna que identifica a linha de forma única, normalmente `id`.

**Chave estrangeira (FK)** — uma coluna que aponta para o `id` de outra tabela. Em
`transactions.account_id` você guarda qual conta é a dona daquela transação. É isso que
cria os relacionamentos.

**Constraint** — uma regra que o banco mesmo garante, por exemplo "este campo não pode ser
nulo" ou "esta combinação de colunas não pode repetir". É sua rede de proteção: o banco
recusa dado inválido mesmo quando seu código tem bug.

**Índice (index)** — estrutura que acelera buscas numa coluna. Sem índice, buscar uma
transação em 50 mil linhas faz o banco ler as 50 mil.

**Transação de banco** — um bloco de operações que acontece "tudo ou nada". Se você está
importando 300 transações e a nº 250 falha, uma transação de banco desfaz as 249 anteriores.
Não confunda com as transações financeiras do sistema; é uma coincidência infeliz de nome.

**Controller** — a classe no back-end que recebe a requisição HTTP, chama o model e devolve
a resposta.

**Rota** — o mapeamento de uma URL + método HTTP para um controller.
`GET /accounts` → `AccountsController.index`.

**Seed** — script que popula o banco com dados iniciais (por exemplo, a lista de categorias
padrão).

---

## 5. O modelo de dados

Este é o coração do projeto. Se o modelo estiver certo, o resto é digitação. Se estiver
errado, você vai reescrever telas inteiras na Fase 6.

### 5.1 Entidades

```
User                 as duas pessoas que usam o sistema
Institution          banco/instituição (Nubank, Itaú, ...)
Account              conta: corrente, poupança, cartão de crédito, investimento
Category             categoria de gasto/receita, hierárquica
Transaction          o centro de tudo
Transfer             liga duas transações de uma transferência entre contas próprias
CreditCardStatement  fatura do cartão
Budget               orçamento por categoria e mês
Goal                 meta de economia
Recurrence           lançamento recorrente (salário, aluguel)
Rule                 auto-categorização por padrão de descrição
ImportBatch          lote de importação, para auditoria e desfazer
Connection           conexão com agregador (só na Fase 8)
```

### 5.2 Tabelas principais

**`users`**

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | bigint PK | |
| `name` | varchar | |
| `email` | varchar | UNIQUE |
| `password` | varchar | hash, nunca texto puro |
| `created_at` / `updated_at` | timestamp | |

**`accounts`**

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | bigint PK | |
| `user_id` | bigint FK → users | dono da conta |
| `institution_id` | bigint FK → institutions | nullable |
| `name` | varchar | "Nubank corrente" |
| `type` | enum | `checking`, `savings`, `credit_card`, `investment`, `cash` |
| `initial_balance_cents` | bigint | saldo no momento do cadastro |
| `currency` | char(3) | `BRL` |
| `archived_at` | timestamp | nullable — arquivar em vez de apagar |

**`categories`**

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | bigint PK | |
| `user_id` | bigint FK → users | nullable: nulo = categoria padrão do sistema |
| `parent_id` | bigint FK → categories | nullable, para subcategorias |
| `name` | varchar | |
| `kind` | enum | `income`, `expense` |
| `color` | varchar | para os gráficos |

**`transactions`** — a tabela mais importante

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | bigint PK | |
| `user_id` | bigint FK → users | redundante com a conta, mas simplifica o isolamento |
| `account_id` | bigint FK → accounts | |
| `category_id` | bigint FK → categories | nullable (não categorizada) |
| `transfer_id` | bigint FK → transfers | nullable — ver regra de ouro nº 2 |
| `statement_id` | bigint FK → credit_card_statements | nullable |
| `import_batch_id` | bigint FK → import_batches | nullable |
| `amount_cents` | bigint | **negativo = saída, positivo = entrada** |
| `description` | varchar | |
| `counterparty` | varchar | nullable — quem recebeu/pagou |
| `date` | date | quando aconteceu (data da compra) |
| `posted_at` | date | nullable — quando caiu na conta |
| `status` | enum | `pending`, `posted` |
| `source` | enum | `manual`, `ofx`, `csv`, `open_finance` |
| `external_id` | varchar | nullable — id na origem |
| `notes` | text | nullable |

Constraints obrigatórias:
- `UNIQUE (account_id, external_id)` — a regra de ouro nº 3
- índice em `(user_id, date)` — todo relatório filtra por isso

**`transfers`**

| Coluna | Tipo |
|---|---|
| `id` | bigint PK |
| `user_id` | bigint FK → users |
| `date` | date |
| `amount_cents` | bigint (sempre positivo) |

As duas transações apontam para ela via `transfer_id`: uma com valor negativo na conta de
origem, outra positiva no destino.

**`credit_card_statements`** (fatura)

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | bigint PK | |
| `account_id` | bigint FK → accounts | tem que ser `type = credit_card` |
| `reference_month` | date | mês de competência |
| `closing_date` | date | fechamento |
| `due_date` | date | vencimento |
| `total_cents` | bigint | |
| `paid_at` | timestamp | nullable |

**`budgets`**

| Coluna | Tipo |
|---|---|
| `id` | bigint PK |
| `user_id` | bigint FK → users |
| `category_id` | bigint FK → categories |
| `reference_month` | date |
| `limit_cents` | bigint |

`UNIQUE (user_id, category_id, reference_month)`.

**`import_batches`**

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | bigint PK | |
| `user_id` | bigint FK → users | |
| `account_id` | bigint FK → accounts | |
| `filename` | varchar | |
| `imported_count` | int | quantas entraram |
| `skipped_count` | int | quantas eram duplicadas |
| `created_at` | timestamp | |

Guardar o lote permite desfazer uma importação errada inteira — e você vai errar uma.

### 5.3 Decisão pendente: finanças separadas ou compartilhadas?

O modelo acima isola tudo por `user_id`: **cada pessoa vê só o que é dela**.

Se vocês duas forem um casal querendo enxergar as finanças **juntas** (contas conjuntas,
orçamento do casal, relatório somado), o modelo precisa de outra entidade — um `Workspace`
ou `Household`, com `workspace_id` nas tabelas em lugar de `user_id`, e usuários podendo
pertencer ao mesmo workspace.

**Recomendação: comece com `user_id`.** É muito mais simples de entender agora, e migrar
para workspace depois é uma migration mais um ajuste nas queries — chato, mas não é
reescrita. Fazer o contrário (construir workspace e descobrir que não precisava) custa
complexidade em todas as fases.

**Mas decida antes da Fase 3.** Depois que houver transações, faturas e orçamentos, a
migração fica bem mais cara.

---

## 6. As quatro regras de ouro

Estas não são preferências. São os erros que custam mais caro em sistemas financeiros.

### Regra 1 — Dinheiro é número inteiro, nunca decimal de ponto flutuante

Guarde **centavos** em `bigint`. R$ 10,50 vira `1050`.

Nunca use `float` ou `double` para dinheiro. Em ponto flutuante, `0.1 + 0.2` resulta em
`0.30000000000000004`. Num sistema de finanças isso vira centavo que aparece e desaparece,
saldo que não fecha, e um bug que você vai caçar por semanas sem achar.

Converta para reais **apenas na hora de exibir na tela**. Toda a matemática acontece em
centavos inteiros.

### Regra 2 — Transferência entre contas próprias não é receita nem despesa

Você move R$ 500 da corrente para a poupança. Se isso virar duas transações soltas, seu
relatório mostra R$ 500 de despesa e R$ 500 de receita que nunca existiram. Seus gráficos
mentem e você perde a confiança no sistema.

Por isso existe a tabela `transfers` e o campo `transfer_id`. Ele liga as duas pontas, e
todo relatório de receita/despesa **exclui** transações que têm `transfer_id` preenchido.

> Existe uma alternativa mais "correta": partidas dobradas de verdade, como na contabilidade
> real. É mais poderosa e bem mais complexa. Valor assinado + `transfer_id` é o meio-termo
> honesto para este projeto.

### Regra 3 — `UNIQUE (account_id, external_id)` é o que te protege de duplicar tudo

Toda importação e toda sincronização vai te entregar transações que você já tem. Sem essa
constraint única no banco, cada importação do mesmo extrato duplica seu histórico, e o
saldo vira ficção.

Com ela, o banco recusa a duplicata mesmo se o seu código esquecer de checar. Deixe o banco
te proteger de você mesmo — essa é a mentalidade certa para dados financeiros.

### Regra 4 — Fonte de transações é uma interface, não um `if`

Importação manual, OFX, CSV e Open Finance são quatro implementações da mesma ideia:
*"me devolva uma lista de transações normalizadas"*.

Defina um contrato único (algo como `TransactionSource` com um método que devolve sempre o
mesmo formato) e faça cada origem implementar esse contrato. Assim, plugar o Pluggy na
Fase 8 é escrever um adaptador novo — não mexer no núcleo do sistema.

Se você espalhar `if (source === 'ofx')` pelo código, a Fase 8 vira reescrita.

---

## 7. Multiusuário: o isolamento de dados

Com duas pessoas usando o sistema, **todo** acesso a dado precisa ser filtrado pelo usuário
logado. Isso é segurança, não funcionalidade.

O erro clássico (chamado **IDOR**) é confiar no id que vem da URL:

```
GET /accounts/42     ← e se a conta 42 for da outra pessoa?
```

Se o back-end buscar `Account.find(42)` e devolver, qualquer usuário logado lê os dados do
outro trocando o número na URL. A regra:

> Toda query de leitura e escrita filtra por `user_id` do usuário autenticado.
> Buscar por id sozinho, nunca.

Na prática: em vez de "procure a conta 42", a query é sempre "procure a conta 42 **que
pertence ao usuário logado**". Se não achar, responda 404.

No Adonis isso tende a virar um padrão repetido em todo controller — vale centralizar num
lugar só (um método no model, um service, ou um middleware) para não esquecer num endpoint.
**Esquecer em um único endpoint já é um vazamento de dados.**

---

## 8. Estrutura de pastas

```
Finance-Operations System/
├── backEnd/                 AdonisJS 7
│   ├── app/
│   │   ├── models/          Account, Transaction, Category...
│   │   ├── controllers/     um por recurso
│   │   ├── validators/      schemas VineJS
│   │   ├── services/        regras de negócio (ex.: criar transferência)
│   │   ├── sources/         implementações de TransactionSource (regra 4)
│   │   └── middleware/
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/         categorias padrão
│   └── start/routes.ts
│
├── frontEnd/                React + Vite
│   └── src/
│       ├── pages/           uma por tela
│       ├── components/      reutilizáveis
│       ├── features/        agrupado por domínio (accounts/, transactions/)
│       ├── lib/             cliente HTTP, formatação de moeda
│       └── hooks/
│
└── docs/
    └── ROADMAP.md
```

A pasta `services/` importa: a lógica de "criar uma transferência cria duas transações
ligadas" não pertence ao controller nem ao model. Controllers finos, models sem regra de
negócio complexa.

---

## 9. As fases

Cada fase entrega algo que **funciona de ponta a ponta**, do banco até a tela. Nunca passe
semanas no back-end sem ver uma tela funcionando — é o caminho mais rápido para desistir.

---

### Fase 0 — Ambiente

**Objetivo:** fazer back-end e front-end subirem e conversarem.

- Instalar Node 24+
- Subir PostgreSQL com Docker (`docker-compose.yml` com um serviço de Postgres)
- Criar o projeto Adonis dentro de `backEnd/`
- Criar o projeto React + Vite dentro de `frontEnd/`
- Configurar `.env` no back-end com a conexão do banco
- Fazer o React chamar um endpoint de teste do Adonis e exibir a resposta
- Resolver o CORS (vai dar erro de CORS; é esperado)

**Conceitos novos:** terminal, gerenciador de pacotes, variáveis de ambiente, portas,
CORS, Docker básico.

**Pronto quando:** você roda dois comandos, abre o navegador e vê na tela um dado que veio
do back-end.

---

### Fase 1 — Seu primeiro CRUD: Contas (sem login)

**Objetivo:** aprender o caminho completo banco → API → tela, sem a complexidade de
autenticação atrapalhando.

Nesta fase o sistema não tem usuários ainda. É de propósito.

- Migration da tabela `institutions` + seed com alguns bancos
- Migration da tabela `accounts` (sem `user_id` ainda)
- Model `Account` com o relacionamento para `Institution`
- Controller com as cinco ações: listar, ver uma, criar, atualizar, arquivar
- Validator VineJS para criar e atualizar
- Rotas REST
- Front-end: tela de listagem, formulário de criação, edição e arquivamento
- TanStack Query para buscar e invalidar o cache depois de criar

**Conceitos novos:** migration, model, ORM, controller, rota, validação, status HTTP,
TanStack Query, React Hook Form.

**Pronto quando:** você cadastra uma conta pela tela, recarrega a página e ela continua lá.

**Dica:** faça o caminho inteiro de **uma** ação (criar) antes de partir para as outras.
Entender um fluxo completo ensina mais do que cinco pela metade.

---

### Fase 2 — Autenticação e multiusuário

**Objetivo:** duas pessoas, dados isolados.

- Migration de `users`
- `@adonisjs/auth` com **cookie httpOnly de sessão** (não token no `localStorage` — ver
  seção 11)
- Cadastro, login, logout, "quem sou eu"
- Migration adicionando `user_id` em `accounts`
- Aplicar o isolamento da seção 7 em **todos** os endpoints de conta
- Front-end: tela de login, rotas protegidas, redirecionar quem não está logado

**Conceitos novos:** hash de senha, sessão, cookie, middleware, autenticação vs
autorização, IDOR.

**Pronto quando:** você cria dois usuários, cadastra contas em cada um, e confirma que um
não vê nem acessa as contas do outro — inclusive trocando o id na URL na mão.

---

### Fase 3 — O núcleo: Categorias e Transações

**Objetivo:** o sistema começa a ser útil.

> **Decida antes desta fase:** `user_id` ou `workspace_id` (seção 5.3).

- Migrations de `categories` (hierárquica) e `transactions`
- Seed de categorias padrão (alimentação, transporte, moradia, salário...)
- CRUD de categorias e subcategorias
- CRUD de transações com `amount_cents` inteiro (regra 1)
- Helper de formatação de moeda no front (centavos → `R$ 1.234,56`) e no input
  (texto → centavos)
- Migration de `transfers` + service de transferência criando as duas transações ligadas
  (regra 2), dentro de uma transação de banco
- Listagem de transações com filtros: período, conta, categoria, texto
- Paginação

**Conceitos novos:** relacionamento hierárquico (auto-referência), transação de banco,
query com múltiplos filtros, paginação, formatação de moeda.

**Pronto quando:** você lança despesas e receitas manualmente, faz uma transferência entre
duas contas, e os saldos das duas mudam corretamente.

---

### Fase 4 — Dashboard e relatórios

**Objetivo:** transformar dados em respostas.

- Saldo atual por conta e saldo total
- Entradas, saídas e resultado do mês
- Gasto por categoria no período (gráfico de pizza ou barras)
- Evolução mensal (gráfico de linha, últimos 12 meses)
- **Excluir transferências de todos os relatórios de receita/despesa** (regra 2)
- Adicionar Recharts aqui

**Conceitos novos:** agregação em SQL (`SUM`, `GROUP BY`), índices e performance,
gráficos, cálculo de saldo (saldo inicial + soma das transações).

**Pronto quando:** você abre o dashboard e os números batem com uma conferência na mão.

**Aqui você sente a primeira dor de performance.** Aproveite: aprenda a ler o plano de
execução de uma query (`EXPLAIN`) e a criar índice onde falta.

---

### Fase 5 — Importação de OFX e CSV ⭐ dados reais

**Objetivo:** parar de digitar tudo. **É aqui que o sistema passa a valer a pena de verdade.**

- Definir o contrato `TransactionSource` (regra 4) — faça isso **antes** de escrever o
  parser
- Upload de arquivo
- Parser de **OFX** (formato que quase todo banco brasileiro exporta no internet banking).
  Procure um parser no npm e confira se está mantido; OFX é um formato velho e estranho
- Parser de **CSV** com mapeamento de colunas configurável (cada banco exporta diferente)
- Deduplicação via `external_id` + a constraint UNIQUE (regra 3)
- Tela de pré-visualização: mostrar o que vai entrar e o que será ignorado como duplicata,
  **antes** de confirmar
- `import_batches` para auditoria e para desfazer o lote inteiro
- Migration de `rules` + auto-categorização por padrão de descrição

**Conceitos novos:** upload, parsing, encoding (vai aparecer acentuação quebrada),
idempotência, operação em lote dentro de transação de banco, desfazer.

**Pronto quando:** você baixa o extrato OFX do seu banco, importa, e as transações entram
categorizadas e sem duplicar — e importar o mesmo arquivo duas vezes não muda nada.

---

### Fase 6 — Cartão de crédito: faturas e parcelas

**Objetivo:** a parte mais difícil de modelar. Deixada para quando você já tem base.

A dificuldade: uma compra de 23/01 em 3x no cartão com fechamento dia 05 afeta **três**
faturas, e nenhuma delas é "janeiro". Competência e caixa são datas diferentes — é por isso
que `transactions` tem `date` e `posted_at` separados.

- Migration de `credit_card_statements`
- Regras de fechamento e vencimento por conta de cartão
- Alocar transação na fatura certa a partir da data e do dia de fechamento
- Compra parcelada: gerar N transações ligadas, uma por fatura
- Tela de fatura: itens, total, status
- Pagamento de fatura = transferência da conta corrente para o cartão (regra 2!)

**Conceitos novos:** modelagem temporal, competência vs caixa, geração de registros
derivados, aritmética de datas (e as armadilhas de fuso horário).

**Pronto quando:** você lança uma compra em 3x e ela aparece corretamente distribuída em
três faturas, e pagar a fatura não conta como despesa nova.

---

### Fase 7 — Orçamentos, metas e recorrências

- `budgets`: limite por categoria e mês, com acompanhamento no dashboard e alerta ao
  estourar
- `goals`: metas de economia com progresso
- `recurrences`: lançamentos recorrentes (salário, aluguel) gerados automaticamente
- Job agendado para materializar as recorrências do mês

**Conceitos novos:** jobs agendados / cron, geração automática de registros, regras de
negócio mais ricas.

---

### Fase 8 — Open Finance (sandbox do Pluggy)

**Objetivo:** aprender a integração real. Dados simulados — reveja a seção 3.

- Criar conta no Pluggy e pegar as credenciais do sandbox
- Migration de `connections` com tokens **criptografados** no banco
- Fluxo de conexão (Pluggy Connect) no front
- Implementar `OpenFinanceSource` cumprindo o contrato da regra 4 — e perceber que o núcleo
  do sistema não precisa mudar nada
- Webhook para receber atualizações
- Sincronização incremental com deduplicação (regra 3 de novo)
- Tratar expiração de consentimento e pedir renovação ao usuário

**Conceitos novos:** OAuth 2.0, webhooks, criptografia de dados sensíveis em repouso,
sincronização incremental, ciclo de vida de consentimento, lidar com API de terceiro que
falha.

**Pronto quando:** você conecta uma instituição do sandbox e as transações aparecem no mesmo
lugar que as importadas por OFX, sem código novo no núcleo.

---

### Fase 9 — Produção

- Deploy do back-end e do front-end
- HTTPS obrigatório
- Variáveis de ambiente de produção (fora do Git!)
- **Backup automático do banco** — são finanças de duas pessoas, perder dado não é opção
- CI no GitHub Actions: rodar testes a cada push
- Rate limiting no login
- Monitoramento de erro

---

## 10. Como estudar durante o projeto

- **Uma fase por vez, até funcionar.** Não comece a Fase 3 com a Fase 2 pela metade.
- **Escreva o teste quando doer.** Testes em tudo desde a Fase 0 vira burocracia e desânimo.
  Mas na Fase 5 (importação) e na Fase 6 (faturas) teste de verdade compensa muito — são as
  partes com regra complicada e difícil de conferir na mão.
- **Commits pequenos e frequentes**, com mensagem que diz o *porquê*. O Git já está
  configurado.
- **Quando travar mais de 30 minutos**, escreva o problema em uma frase. Metade das vezes
  você resolve escrevendo.
- **Leia o erro inteiro.** A resposta está quase sempre lá, na terceira linha.
- **Não copie código que você não entende.** Num sistema financeiro, código mágico que
  funciona hoje é bug silencioso amanhã.

---

## 11. Segurança

Não é opcional: são dados financeiros reais de duas pessoas.

- **Senhas** sempre com hash (o Adonis já faz; nunca contorne)
- **Autenticação por cookie httpOnly**, não token em `localStorage`. `localStorage` é
  legível por qualquer JavaScript da página — um XSS rouba a sessão. Cookie httpOnly o JS
  não lê
- **Isolamento por usuário em todo endpoint** (seção 7). Um endpoint esquecido = vazamento
- **Tokens de agregador criptografados** no banco e **nunca em log**
- **`.env` fora do Git** — já está no `.gitignore`
- **Nunca** armazene número completo de cartão de crédito
- **Validação no back-end sempre**, mesmo com validação no front. O front é só conveniência;
  qualquer um pode chamar sua API direto
- **Rate limiting** no login, contra tentativa de força bruta
- **LGPD:** permita exportar e excluir todos os dados de um usuário

---

## 12. Decisões pendentes

| # | Decisão | Quando decidir | Recomendação |
|---|---|---|---|
| 1 | `user_id` ou `workspace_id` (finanças separadas ou do casal) | **antes da Fase 3** | Começar com `user_id` |
| 2 | Multi-moeda | só se precisar | Só BRL; a coluna `currency` já fica no banco |
| 3 | Onde hospedar | Fase 9 | Decidir lá |
| 4 | App mobile | depois da Fase 9 | O React responsivo atende por bastante tempo |

---

## Referências

- [Documentação do AdonisJS](https://docs.adonisjs.com)
- [Releases do AdonisJS](https://docs.adonisjs.com/releases)
- [TanStack Query](https://tanstack.com/query)
- [Preços da Pluggy](https://www.pluggy.ai/en/pricing)
- [Open Finance Brasil](https://openfinancebrasil.org.br)
