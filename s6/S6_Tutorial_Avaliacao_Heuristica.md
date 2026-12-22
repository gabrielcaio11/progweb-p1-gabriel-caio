
# S6 · Mãos à Obra — Avaliação heurística e acessibilidade

**Programação Web · UEPB · 2026.2 · Semana 6 · Aula 2 (2h)**
**Prof. Rodrigo Alves Costa**

> Este tutorial é completo: quem faltou consegue fazer sozinho. Siga na ordem. Cada passo termina com um **checkpoint**; se o seu resultado não bater, pare e veja a seção **Problemas comuns**, no fim.

---

## Na Aula 1 vimos…

- **As 10 heurísticas de Nielsen** (slides 9 e 10) são um checklist de inspeção. Na Parte A você usa esse checklist em uma tela que não foi feita por você.
- **Heurística é decisão de código** (slide 11): a mesma chamada à API pode deixar o usuário no escuro ou contar o que está acontecendo.
- **Os seis ganhos rápidos de acessibilidade** (slide 17): idioma, texto alternativo, rótulo, botão de verdade, contraste e foco. São os consertos dos Passos A6, A7 e A8.
- **Uma SPA assume três tarefas que o navegador fazia** (slide 18): avisar que está carregando, anunciar o que mudou e devolver o foco. O Lighthouse não detecta nenhuma das três.
- **Cada problema é registrado com gravidade de 0 a 4** (slide 21). Na Parte B você faz isso no frontend do seu Projeto 1.

## O que você vai produzir hoje

| Parte | Onde | O quê |
|---|---|---|
| A | `s6/painel/` | O painel de clientes, do jeito ruim (1º commit) até consertado (um commit por conserto) |
| A | `s6/ACHADOS.md` | A lista dos problemas que a turma encontrou e as notas do Lighthouse |
| B | `REL_HEURISTICA.md` (raiz) | O relatório de avaliação heurística do **seu** frontend |
| B | `frontend/` | Dois problemas do relatório corrigidos, um commit para cada |
| B | `docs/s6/` | Os prints usados como evidência |

Entregável: **um pull request** da branch `feature/s6-heuristica`, com o link postado no Google Classroom até **quinta-feira, 23h59**. O PR fica **aberto, sem merge**.

---

# Setup (10 min)

## Passo 0.1 — Conferir as ferramentas

```bash
node -v     # 22 ou superior
git --version
```

Você também precisa de um navegador com **Lighthouse**: o **Google Chrome** ou o **Microsoft Edge** (os dois têm a aba *Lighthouse* no DevTools). O Firefox não tem.

## Passo 0.2 — Atualizar a `main` e criar a branch de hoje

Desta vez **não há pull request da semana passada para mesclar**: o Projeto 1 foi entregue direto na `main`.

Na raiz do seu repositório `progweb-p1-nome-sobrenome`:

```bash
git switch main
git pull
git switch -c feature/s6-heuristica
```

### ✅ Checkpoint 0.2
`git status` mostra `On branch feature/s6-heuristica` e nada a commitar.

## Passo 0.3 — Baixar os anexos

Da atividade no Google Classroom, baixe:

- `S6_painel-ruim.zip` (a tela da Parte A);
- `S6_Planilha_Avaliacao_Heuristica.md` (o checklist e o modelo do relatório).

---

# Parte A — Avaliar e consertar o painel (50 min)

O professor faz no computador dele; você replica no seu.

## Passo A1 — Colocar o painel no repositório e servir

Descompacte o `S6_painel-ruim.zip` **dentro de uma pasta `s6/`**, na raiz do repositório. O resultado tem de ser este:

```text
s6/
└── painel/
    ├── index.html
    ├── css/style.css
    ├── img/logo.svg
    └── js/
        ├── api-fake.js
        └── main.js
```

Faça o commit **antes de mexer em qualquer coisa**. É o "antes" da história:

```bash
git add s6
git commit -m "s6: painel de clientes como veio (antes da avaliação)"
```

Sirva o painel por HTTP, como na Semana 4:

```bash
cd s6/painel
npx http-server -p 5500 -c-1
```

Abra **http://localhost:5500**.

> **Não precisa de backend.** O arquivo `js/api-fake.js` imita a `banco-api`: guarda os clientes em memória, demora quase 1 segundo para responder e devolve erros no formato `{ status, erro }`. Ele **não faz parte da avaliação** e não deve ser alterado.

### ✅ Checkpoint A1
Aparece uma tela cinza-clara com o título `SISBANK :: MÓDULO CAD_CLI v0.3`, três campos, um botão vermelho `POST` e, depois de um instante, uma tabela com três clientes (Ana, Bruno e Carla).

## Passo A2 — Usar antes de julgar (3 min)

Antes de abrir qualquer checklist, tente fazer três tarefas, como se fosse um funcionário novo do banco:

1. Cadastrar **Davi Melo**, CPF **111.222.333-44**, e-mail `davi@exemplo.com`.
2. Trocar o nome de **Bruno Souza** para **Bruno S. Souza**.
3. Remover a **Carla Dias**.

Anote, em uma palavra, o que você sentiu em cada tarefa. Esse desconforto é o material da avaliação.

> **O que deve acontecer na tarefa 1:** você clica em `POST`, nada acontece por um segundo e aparece, minúsculo, no canto de baixo da tela, `Erro 422`. Dois segundos depois ele some. (O CPF tem de ser só números, mas a tela não diz isso em lugar nenhum. E o CPF `11122233344` já é da Ana: aí o erro vira `Erro 409`.)

## Passo A3 — Inspecionar pelas 10 heurísticas (12 min)

Abra a `S6_Planilha_Avaliacao_Heuristica.md` e percorra a tela **heurística por heurística**. Para cada uma, pergunte: *esta tela respeita este princípio?*

Crie o arquivo `s6/ACHADOS.md` e registre cada problema em uma linha:

```markdown
# S6 · Parte A — Achados no painel de clientes

Avaliador(a): <seu nome>

| # | Onde | O que observei | Heurística | Gravidade (0–4) |
|---|------|----------------|------------|-----------------|
| 1 | Botão de salvar | Está escrito "POST" | 2 (mundo real) | 3 |
| 2 | | | | |

## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: __
- Depois do Passo A6: __
- Depois do Passo A7: __
- Depois do Passo A8: __

## Teste do teclado

- Antes: consegui cadastrar um cliente só com o teclado? __
- Depois: __
```

Regras da inspeção:

- Escreva **o que aparece na tela**, não a causa no código. "Aparece `Erro 409`" é observação; "o `catch` está errado" é diagnóstico.
- Um problema pode violar duas heurísticas. Registre a principal.
- **Meta: pelo menos 8 problemas**, cobrindo pelo menos 5 heurísticas diferentes.

### ✅ Checkpoint A3
O seu `ACHADOS.md` tem 8 ou mais linhas. O painel tem **25 problemas plantados**; ninguém acha todos sozinho, e é por isso que a avaliação heurística é feita por várias pessoas.

## Passo A4 — Lighthouse (5 min)

1. Abra uma **janela anônima** (Ctrl+Shift+N) em `http://localhost:5500`. Extensões do navegador alteram a nota.
2. Abra o DevTools (**F12**) e a aba **Lighthouse**. Se ela não aparecer, clique em `»`.
3. Configure:
   - **Mode:** Navigation (Default);
   - **Device:** Desktop;
   - **Categories:** deixe marcada **só** *Accessibility*.
4. Clique em **Analyze page load** (*Analisar carregamento de página*).

Anote a nota no `ACHADOS.md` e leia a lista de reprovações. Clique em cada uma: o Lighthouse mostra o elemento exato.

### ✅ Checkpoint A4
A nota fica **por volta de 47**, com oito reprovações:

| O Lighthouse reclama de… | Tradução |
|---|---|
| Background and foreground colors do not have a sufficient contrast ratio | Contraste insuficiente (em 21 elementos) |
| Document doesn't have a `<title>` element | A página não tem título |
| `<html>` element does not have a `[lang]` attribute | A página não declara o idioma |
| Image elements do not have `[alt]` attributes | A logo não tem texto alternativo |
| `[user-scalable="no"]` is used in the `<meta name="viewport">` | O zoom foi bloqueado |
| Heading elements are not in a sequentially-descending order | Pulou de `<h1>` para `<h4>` |
| Document does not have a main landmark | Não existe `<main>` |
| `<td>` elements in a large `<table>` do not have table headers | A tabela não tem `<th>` |

> A nota foi medida com o Lighthouse 13.6 (Chrome 153). Na sua máquina pode variar alguns pontos.

**Repare no que o Lighthouse NÃO disse:** nada sobre os campos sem rótulo (o `placeholder` engana o teste), nada sobre o botão `POST` ser um `<div>`, nada sobre o foco invisível, nada sobre a falta de avisos. É para isso que serve o próximo passo.

## Passo A5 — O teste do teclado (5 min)

1. Clique uma vez em uma área vazia da página e **solte o mouse**.
2. Aperte **Tab** várias vezes. Use **Shift+Tab** para voltar.
3. Tente cadastrar um cliente: preencha os três campos e envie.

Responda no `ACHADOS.md`:

- Dá para ver **onde está o foco**?
- O Tab chega no botão `POST`? E no `✕` de remover?
- **Enter** dentro de um campo envia o formulário?

### ✅ Checkpoint A5
O foco é **invisível**. O Tab passa pelos três campos e pelos três links `alt`, e **nunca chega** no `POST` nem no `✕`. Enter não faz nada. Conclusão: **quem não usa mouse não consegue cadastrar nem remover ninguém nesta tela.** E o Lighthouse não avisou.

---

Agora os consertos, em três passos. **A cada passo: salve, recarregue, rode o Lighthouse de novo e anote a nota.**

## Passo A6 — Conserto 1: o documento (`index.html`)

São sete trocas no `s6/painel/index.html`. Nenhuma mexe no JavaScript.

| # | Antes | Depois | Por quê |
|---|---|---|---|
| 1 | `<html>` | `<html lang="pt-BR">` | O leitor de tela precisa saber em que língua ler |
| 2 | `<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">` | `<meta name="viewport" content="width=device-width, initial-scale=1">` | Bloquear o zoom prejudica quem tem baixa visão |
| 3 | *(não existe)* | `<title>Clientes · Banco UEPB</title>`, logo abaixo do viewport | A aba e o leitor de tela precisam do nome da página |
| 4 | `<div class="topo">` … `</div>` | `<header class="topo">` … `</header>` | HTML semântico: é o cabeçalho |
| 5 | `<img src="img/logo.svg" width="36" height="36">` | `<img src="img/logo.svg" width="36" height="36" alt="">` | A logo é enfeite (o nome está ao lado): `alt` vazio |
| 6 | `<h1>SISBANK :: MÓDULO CAD_CLI v0.3</h1>` | `<h1>Banco UEPB · Clientes</h1>` | Heurística 2: a língua do usuário |
| 7 | `<div class="container">` … `</div>` | `<main class="container">` … `</main>` | Marca o conteúdo principal |

E os dois subtítulos:

| Antes | Depois |
|---|---|
| `<h4>Registro</h4>` | `<h2>Novo cliente</h2>` |
| `<h4>Registros (GET /clientes)</h4>` | `<h2>Clientes cadastrados</h2>` |

> Depois de um `<h1>` vem um `<h2>`, não um `<h4>`. Título se escolhe pelo **nível**, não pelo tamanho da letra: o tamanho é assunto do CSS.

<details>
<summary><strong>Arquivo completo depois do Passo A6</strong> (para conferir)</summary>

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Clientes · Banco UEPB</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet"
        integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <header class="topo">
    <img src="img/logo.svg" width="36" height="36" alt="">
    <h1>Banco UEPB · Clientes</h1>
    <div class="debug">store v0.3 | req: <span id="req">0</span> | env=dev | build 2026-11</div>
  </header>

  <main class="container">
    <div class="row">
      <div class="col-lg-4">
        <h2>Novo cliente</h2>
        <input id="nome" class="form-control" placeholder="nm_cliente">
        <input id="cpf" class="form-control" placeholder="nr_doc">
        <input id="email" class="form-control" placeholder="ds_email">
        <div id="salvar" class="botao botao-vermelho">POST</div>
      </div>

      <div class="col-lg-8">
        <h2>Clientes cadastrados</h2>
        <table class="table">
          <tbody>
            <tr><td><b>id</b></td><td><b>nm</b></td><td><b>doc</b></td><td><b>email</b></td><td></td></tr>
          </tbody>
          <tbody id="lista"></tbody>
        </table>
      </div>
    </div>
  </main>

  <div id="erro" class="erro"></div>

  <script type="module" src="js/main.js"></script>
</body>
</html>
```

</details>

Commit:

```bash
git add s6/painel/index.html
git commit -m "s6: conserto 1 - idioma, titulo, alt, landmarks e hierarquia de titulos"
```

### ✅ Checkpoint A6
A tela continua feia e funcionando igual. O Lighthouse sobe para **cerca de 93**. Sobram duas reprovações: contraste e tabela sem cabeçalho.

## Passo A7 — Conserto 2: o CSS (`css/style.css`)

Abra o `s6/painel/css/style.css` e leia a primeira regra:

```css
* { outline: none !important; }
```

Essa linha apaga o contorno de foco de **todos** os elementos da página. Alguém a escreveu porque achou o contorno feio. As demais regras escolhem cinzas-claros sobre fundo claro e letras de 10 a 13 px.

**Apague todo o conteúdo do arquivo** e deixe só isto:

```css
/* Só o que o Bootstrap não entrega pronto. */
.topo { background: #065A82; color: #fff; padding: 12px 16px; margin-bottom: 16px;
        display: flex; gap: 12px; align-items: center; }
.topo h1 { font-size: 1.25rem; margin: 0; }

h2 { font-size: 1.15rem; margin: 8px 0 12px; }

/* Foco SEMPRE visível para quem navega pelo teclado. */
:focus-visible { outline: 3px solid #21295C; outline-offset: 2px; }
```

**Pare e explique:**
- O Bootstrap já entrega contraste e tamanho de letra adequados. O CSS antigo **estragava** o que vinha pronto. A correção foi, na maior parte, apagar.
- Branco sobre `#065A82` dá mais de 7:1 de contraste; o mínimo para texto normal é 4,5:1.
- `:focus-visible` mostra o contorno quando a navegação é por teclado e o esconde no clique do mouse. É o meio-termo entre o "feio" e o "inacessível".
- Para conferir uma cor: no DevTools, aba *Elements*, clique no quadradinho da cor em *Styles*. O seletor mostra a **razão de contraste** e avisa se passa em AA.

Commit:

```bash
git add s6/painel/css/style.css
git commit -m "s6: conserto 2 - contraste e foco visivel"
```

### ✅ Checkpoint A7
Cabeçalho azul-escuro com texto branco, textos pretos, e o foco agora aparece quando você aperta Tab. O Lighthouse marca **100** (ou 99).

**Agora repita o teste do teclado (Passo A5).** O Tab ainda não chega no `POST` nem no `✕`, o Enter ainda não envia, os campos ainda não têm rótulo e a tela ainda não avisa nada.

> **Guarde esta lição: nota 100 no Lighthouse com a tela ainda impossível de usar pelo teclado.** A ferramenta automática verifica uma parte dos critérios. O resto é teste manual.

## Passo A8 — Conserto 3: formulário, tabela e JavaScript

Este é o conserto que resolve as heurísticas. O HTML e o JavaScript mudam juntos, porque um depende do outro.

### A8.1 — `index.html` completo

Substitua **todo** o conteúdo do `s6/painel/index.html` por:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Clientes · Banco UEPB</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet"
        integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <header class="topo">
    <img src="img/logo.svg" width="36" height="36" alt="">
    <h1>Banco UEPB · Clientes</h1>
  </header>

  <main class="container">
    <div id="status" class="alert alert-info" role="status" aria-live="polite">Carregando clientes…</div>

    <div class="row">
      <section class="col-lg-4" aria-labelledby="titulo-form">
        <h2 id="titulo-form">Novo cliente</h2>

        <form id="form-cliente">
          <div class="mb-3">
            <label for="nome" class="form-label">Nome completo</label>
            <input id="nome" name="nome" class="form-control" required minlength="3" autocomplete="name">
          </div>

          <div class="mb-3">
            <label for="cpf" class="form-label">CPF</label>
            <input id="cpf" name="cpf" class="form-control" required inputmode="numeric"
                   pattern="\d{11}" maxlength="11" aria-describedby="cpf-dica">
            <div id="cpf-dica" class="form-text">Somente os 11 números, sem pontos nem traço.</div>
          </div>

          <div class="mb-3">
            <label for="email" class="form-label">E-mail</label>
            <input id="email" name="email" type="email" class="form-control" required autocomplete="email">
          </div>

          <button id="salvar" type="submit" class="btn btn-primary">Salvar cliente</button>
          <button id="cancelar" type="button" class="btn btn-outline-secondary d-none">Cancelar edição</button>
        </form>
      </section>

      <section class="col-lg-8" aria-labelledby="titulo-lista">
        <h2 id="titulo-lista" tabindex="-1">Clientes cadastrados</h2>
        <table class="table align-middle">
          <thead>
            <tr>
              <th scope="col">Nome</th>
              <th scope="col">CPF</th>
              <th scope="col">E-mail</th>
              <th scope="col">Ações</th>
            </tr>
          </thead>
          <tbody id="lista"></tbody>
        </table>
      </section>
    </div>
  </main>

  <script type="module" src="js/main.js"></script>
</body>
</html>
```

**Pare e explique:**
- **Sumiu a barra de depuração** (`store v0.3 | req: … | env=dev`) e a coluna `id`. Isso é informação para o desenvolvedor. *(Heurística 8)*
- **`<div id="status" role="status" aria-live="polite">`**: a região viva. Todo aviso da tela vai para cá, e o leitor de tela lê em voz alta sempre que o texto muda. *(Heurística 1 e slide 18)*
- **`<form>` de verdade**: o Enter volta a enviar e a validação do HTML passa a trabalhar por você. *(Heurística 7)*
- **`<label for="…">` em todo campo**, com nomes de gente: "Nome completo", "CPF", "E-mail". O `placeholder` saiu. *(Heurísticas 2 e 6)*
- **`required`, `minlength`, `pattern="\d{11}"`, `maxlength="11"`, `type="email"`**: o navegador impede o envio errado antes de a requisição sair. *(Heurística 5)*
- **`inputmode="numeric"`**: no celular, abre o teclado de números.
- **`aria-describedby="cpf-dica"`** liga o campo à dica "Somente os 11 números…". Quem enxerga lê; quem usa leitor de tela ouve. *(Heurística 10)*
- **`<button type="submit">` e `<button type="button">`**: botões de verdade, com foco, Enter e Espaço de graça. As cores voltaram ao padrão: azul para salvar. *(Heurística 4)*
- **"Cancelar edição"** nasce escondido (`d-none`) e aparece só durante uma edição. *(Heurística 3)*
- **`<thead>` com `<th scope="col">`**: agora a tabela tem cabeçalho de verdade.
- **`<h2 id="titulo-lista" tabindex="-1">`**: o `tabindex="-1"` permite mandar o foco para o título por JavaScript, sem colocá-lo na ordem do Tab.

### A8.2 — `js/main.js` completo

Substitua **todo** o conteúdo do `s6/painel/js/main.js` por:

```javascript
import { api } from './api-fake.js';

const $ = (id) => document.getElementById(id);
const esc = (texto) => String(texto).replace(/[&<>"']/g, (c) => `&#${c.charCodeAt(0)};`);
const formatarCpf = (cpf) => cpf.replace(/(\d{3})(\d{3})(\d{3})(\d{2})/, '$1.$2.$3-$4');

let clientes = [];
let editando = null;

// Uma única região de status: o leitor de tela anuncia toda troca de texto.
// O prefixo em texto garante que o erro não dependa só da cor.
function avisar(tipo, texto) {
  const classe = { info: 'alert-info', sucesso: 'alert-success', erro: 'alert-danger' };
  const prefixo = { info: '', sucesso: 'Pronto: ', erro: 'Erro: ' };
  $('status').className = `alert ${classe[tipo]}`;
  $('status').textContent = prefixo[tipo] + texto;
}

async function carregar() {
  clientes = await api.listar();
  $('lista').innerHTML = clientes.length === 0
    ? '<tr><td colspan="4">Nenhum cliente cadastrado ainda. Use o formulário ao lado.</td></tr>'
    : clientes.map((c) => `
    <tr>
      <td>${esc(c.nome)}</td><td>${formatarCpf(c.cpf)}</td><td>${esc(c.email)}</td>
      <td>
        <button type="button" class="btn btn-sm btn-outline-primary"
                data-editar="${c.id}" aria-label="Editar ${esc(c.nome)}">Editar</button>
        <button type="button" class="btn btn-sm btn-outline-danger"
                data-remover="${c.id}" aria-label="Remover ${esc(c.nome)}">Remover</button>
      </td>
    </tr>`).join('');
}

function sairDaEdicao() {
  editando = null;
  $('form-cliente').reset();
  $('titulo-form').textContent = 'Novo cliente';
  $('salvar').textContent = 'Salvar cliente';
  $('cancelar').classList.add('d-none');
}

$('form-cliente').addEventListener('submit', async (evento) => {
  evento.preventDefault();
  const dados = { nome: $('nome').value, cpf: $('cpf').value, email: $('email').value };

  $('salvar').disabled = true;
  avisar('info', 'Salvando…');
  try {
    if (editando) await api.atualizar(editando, dados);
    else await api.criar(dados);
    sairDaEdicao();
    await carregar();
    avisar('sucesso', `cliente ${dados.nome} salvo.`);
  } catch (e) {
    avisar('erro', e.erro ?? 'Não foi possível salvar. Tente de novo.');
  } finally {
    $('salvar').disabled = false;
    $('nome').focus();
  }
});

$('cancelar').addEventListener('click', () => {
  sairDaEdicao();
  avisar('info', 'Edição cancelada.');
  $('nome').focus();
});

$('lista').addEventListener('click', async (evento) => {
  const { editar, remover } = evento.target.dataset;

  if (editar) {
    const c = clientes.find((item) => item.id === Number(editar));
    editando = c.id;
    $('nome').value = c.nome;
    $('cpf').value = c.cpf;
    $('email').value = c.email;
    $('titulo-form').textContent = `Editando: ${c.nome}`;
    $('salvar').textContent = 'Salvar alterações';
    $('cancelar').classList.remove('d-none');
    $('nome').focus();
  }

  if (remover) {
    const c = clientes.find((item) => item.id === Number(remover));
    if (!confirm(`Remover ${c.nome}? Esta ação não pode ser desfeita.`)) return;

    avisar('info', `Removendo ${c.nome}…`);
    try {
      await api.remover(c.id);
      if (editando === c.id) sairDaEdicao();
      await carregar();
      avisar('sucesso', `cliente ${c.nome} removido.`);
      $('titulo-lista').focus();   // a linha sumiu: o foco vai para um lugar coerente
    } catch (e) {
      avisar('erro', e.erro ?? 'Não foi possível remover. Tente de novo.');
    }
  }
});

async function iniciar() {
  avisar('info', 'Carregando clientes…');
  await carregar();
  avisar('info', `${clientes.length} cliente(s) na lista.`);
}

iniciar();
```

**Pare e explique**, bloco a bloco:

1. **`avisar(tipo, texto)`**: uma função, uma região de status. O prefixo `Erro:` ou `Pronto:` vai **no texto**, para a mensagem não depender só da cor (verde ou vermelha).
2. **`formatarCpf`**: na tabela o CPF aparece como `111.222.333-44`, do jeito que as pessoas escrevem. *(Heurística 2)*
3. **`carregar()`**: se a lista vier vazia, a tabela diz isso e aponta o que fazer. É o estado **vazio** da Semana 4. Os botões da linha são `<button>` com `aria-label="Remover Ana Lima"`: sem isso, o leitor de tela leria "Remover, Remover, Remover".
4. **O `submit`**: desabilita o botão, avisa "Salvando…", e no fim avisa o sucesso com o nome do cliente ou mostra **a frase que a API mandou** (`e.erro`). O `finally` devolve o botão e o foco. *(Heurísticas 1, 5 e 9)*
5. **Editar**: o título vira "Editando: Bruno Souza", o botão vira "Salvar alterações" e aparece o "Cancelar edição". Não é mais preciso lembrar em que modo a tela está. *(Heurísticas 1, 3 e 6)*
6. **Remover**: pede confirmação com o nome do cliente, avisa "Removendo…", confirma o resultado e **manda o foco para o título da lista**. A linha que tinha o foco deixou de existir; sem isso, o foco cairia no início da página. *(Heurísticas 3 e 5 e slide 18)*

> **Sobre o `confirm()`:** é a confirmação mais simples e já é acessível. Em produto de verdade, "desfazer" costuma ser melhor do que perguntar antes. Fica como desafio.

Commit:

```bash
git add s6/painel
git commit -m "s6: conserto 3 - formulario com rotulos, botoes de verdade, status e foco"
```

### ✅ Checkpoint A8
Refaça as três tarefas do Passo A2, **só com o teclado**:

| Faça | Deve acontecer |
|---|---|
| Recarregue a página | Aparece "Carregando clientes…" e depois "3 cliente(s) na lista." |
| Tab pela página | O foco é visível e passa por: Nome, CPF, E-mail, Salvar, e Editar/Remover de cada linha |
| Preencha só o nome e aperte Enter | O navegador aponta o campo CPF como obrigatório; nada é enviado |
| Davi Melo, CPF `11122233344`, e-mail válido, Enter | "Salvando…" e depois "Erro: Já existe um cliente com este CPF." |
| Troque o CPF para `12312312312`, Enter | "Pronto: cliente Davi Melo salvo." A lista tem 4 linhas e o foco volta para o Nome |
| Tab até "Editar" do Bruno, Enter | O título vira "Editando: Bruno Souza"; o botão, "Salvar alterações"; aparece "Cancelar edição" |
| Clique em "Cancelar edição" | O formulário esvazia e o título volta a "Novo cliente" |
| Tab até "Remover" da Carla, Enter, confirme | "Removendo Carla Dias…", depois "Pronto: cliente Carla Dias removido." O foco vai para "Clientes cadastrados" |

## Passo A9 — Medir de novo e fechar a Parte A

1. Rode o **Lighthouse** outra vez. Deve dar **100**.
2. Complete o `s6/ACHADOS.md` com as quatro notas e o resultado do teste do teclado.
3. Marque, na sua tabela de achados, quais problemas os três consertos resolveram.

Em **outro terminal**, na raiz do repositório (o servidor continua rodando no primeiro):

```bash
git add s6/ACHADOS.md
git commit -m "s6: achados da avaliação do painel e notas do Lighthouse"
git push -u origin feature/s6-heuristica
```

### ✅ Checkpoint A9
`git log --oneline` mostra cinco commits da S6: o painel como veio, os três consertos e os achados. As notas no `ACHADOS.md` ficam perto de **47 → 93 → 100 → 100**.

---

# Parte B — O frontend do seu Projeto 1 (50 min)

Mesmo processo, agora na tela que **você** fez. Atenção: avaliar o próprio trabalho é mais difícil, porque você conhece o caminho que funciona. Use a tela como alguém que nunca a viu.

## Passo B1 — Colocar o seu frontend no ar

Em dois terminais, como na Semana 4:

```bash
# terminal 1
cd backend
npm run dev

# terminal 2
cd frontend
npx http-server -p 5500 -c-1
```

Abra `http://localhost:5500`.

**Não está rodando?** Em ordem de preferência:

1. Avalie a versão **publicada** do seu Projeto 1 (o endereço do deploy está no seu README). As correções do Passo B5 você faz no código local do mesmo jeito.
2. Avalie o `s4/banco-frontend` (com a `s3/banco-api` ligada) e diga isso no início do relatório.
3. Se você não tem nenhum dos dois, fale com o professor ainda hoje.

> Com o backend **desligado**, a tela mostra o estado de erro. Esse estado também é avaliado: a mensagem ajuda o usuário?

## Passo B2 — Lighthouse: a nota de partida

Rode o Lighthouse como no Passo A4 (janela anônima, Desktop, só Accessibility). Anote a nota e salve um print em `docs/s6/` (crie a pasta na raiz do repositório):

```bash
mkdir -p docs/s6
```

Nomes sugeridos: `lighthouse-antes.png`, `p1.png`, `p2.png`…

## Passo B3 — Avaliar

Com a `S6_Planilha_Avaliacao_Heuristica.md` aberta:

1. **Tarefas reais** (5 min): cadastre, edite e remova um item de **cada** entidade. Provoque um erro de propósito (campo vazio, valor duplicado, backend desligado).
2. **As 10 heurísticas** (15 min), uma por vez.
3. **Teste do teclado** (5 min): mouse de lado, Tab, Enter.
4. **Os três itens de SPA** (5 min): enquanto salva, a tela avisa? Depois de remover, para onde vai o foco? Existe uma região `aria-live`?

Para cada problema, tire um print e salve em `docs/s6/`.

> **Terminou cedo?** Troque de lugar com um colega e avaliem o projeto um do outro por 10 minutos. Os achados dele entram no seu relatório com o crédito: "achado por Fulano".

## Passo B4 — Escrever o `REL_HEURISTICA.md`

Crie o arquivo na **raiz** do repositório, seguindo o modelo que está no fim da planilha. Um bloco por problema:

```markdown
## Problema 1
- Onde: formulário de produto
- O que observei: ao salvar com o nome vazio, aparece "Erro 422" e nada mais
- Heurística violada: 9 (reconhecer, diagnosticar e sair do erro)
- Gravidade: 3
- Correção proposta: mostrar a frase que a API devolve no campo "erro"
- Evidência: ![Erro 422 na tela](docs/s6/p1.png)
```

**Mínimo exigido:**

- **5 problemas** ou mais;
- pelo menos **2 de acessibilidade** (rótulo, contraste, foco, teclado, `alt`, idioma…);
- pelo menos **1 específico de SPA** (estado de carregamento, `aria-live` ou foco depois de uma ação);
- gravidade de 0 a 4 em todos;
- o **resumo** no fim, com os **3 problemas que você vai resolver no Projeto 2**.

Não existe interface sem problema, inclusive a sua. Encontrar problemas é sinal de que a avaliação funcionou.

## Passo B5 — Corrigir dois problemas

Escolha **dois** problemas do seu relatório e corrija no `frontend/`. **Um commit para cada**, citando o número do problema:

```bash
git add frontend
git commit -m "s6: corrige problema 2 - rotulos nos campos do formulario"
```

Sugestões, da mais rápida para a mais trabalhosa:

| Problema | Onde mexer | O que fazer |
|---|---|---|
| Página sem idioma ou título | `frontend/index.html` | `<html lang="pt-BR">` e um `<title>` que diga o que a página é |
| Campo só com `placeholder` | `frontend/index.html` | `<label for="…">` ligado ao `id` do campo |
| Imagem sem `alt` | `frontend/index.html` | `alt="descrição"` ou `alt=""` se for enfeite |
| Texto com pouco contraste | `frontend/css/style.css` | Trocar a cor; conferir a razão no DevTools |
| Foco invisível | `frontend/css/style.css` | Remover `outline: none`; acrescentar a regra `:focus-visible` do Passo A7 |
| Aviso que o leitor de tela não ouve | `frontend/index.html` | `role="status"` e `aria-live="polite"` na região onde o seu `js/ui/aviso.js` escreve |
| Erro mostrado como código | `frontend/js/` (onde você trata o `catch`) | Mostrar a frase do campo `erro` da API |
| Remoção sem confirmação | `frontend/js/main.js` | `confirm()` com o nome do item, como no Passo A8 |
| Foco perdido depois de remover | `frontend/js/main.js` | `tabindex="-1"` no título da lista e `.focus()` depois de recarregar |

> O Projeto 1 **já foi entregue**. Estas correções são prática e ficam em um pull request aberto: a `main`, que é o que foi entregue, continua como estava.

## Passo B6 — Medir de novo, fechar o relatório e abrir o PR

1. Rode o Lighthouse outra vez e salve `docs/s6/lighthouse-depois.png`.
2. Complete, no `REL_HEURISTICA.md`, a nota **antes e depois** e a seção **Correções feitas** (quais problemas, em qual commit).
3. Confira que os prints aparecem: abra o `REL_HEURISTICA.md` no VS Code e use **Ctrl+Shift+V** (pré-visualização).

```bash
git add REL_HEURISTICA.md docs/s6
git commit -m "s6: relatorio de avaliacao heuristica do frontend"
git push
```

Abra o pull request:

```bash
gh pr create --base main --head feature/s6-heuristica \
  --title "S6: avaliação heurística e acessibilidade" \
  --body "Painel da Parte A consertado, REL_HEURISTICA.md e duas correções no frontend."
```

**Pelo site:** entre no repositório no GitHub, clique em **Compare & pull request** (o aviso amarelo no topo), confira que a base é `main` e clique em **Create pull request**.

**Não faça o merge.** O merge deste PR é o primeiro passo do Mãos à Obra da próxima semana.

### ✅ Checkpoint B6
O PR está aberto e, na aba **Files changed**, aparecem `s6/`, `REL_HEURISTICA.md`, `docs/s6/` e os arquivos do `frontend/` que você corrigiu. Abrindo o `REL_HEURISTICA.md` pelo GitHub, os prints aparecem.

---

# Plenária (10 min)

Cada fileira diz **um** problema de gravidade 3 ou 4 que encontrou no próprio projeto. O professor anota no quadro. Os mais repetidos são os que o protótipo da próxima semana precisa resolver.

---

# Checklist final

- [ ] Branch `feature/s6-heuristica` criada a partir da `main` atualizada.
- [ ] `s6/painel/` com o painel **consertado** e os commits dos três consertos no histórico.
- [ ] `s6/ACHADOS.md` com 8 ou mais problemas, as quatro notas do Lighthouse e o resultado do teste do teclado.
- [ ] `REL_HEURISTICA.md` na raiz, com 5 ou mais problemas (2 de acessibilidade, 1 de SPA), gravidade em todos e o resumo com os 3 que vão para o Projeto 2.
- [ ] Prints em `docs/s6/`, aparecendo no relatório.
- [ ] Dois problemas corrigidos no `frontend/`, um commit para cada, citados em "Correções feitas".
- [ ] Nota do Lighthouse antes e depois no relatório.
- [ ] Pull request **aberto**, sem merge.
- [ ] Link do PR postado no Google Classroom.

## O que o professor vai conferir

Repositório público; PR aberto a partir de `feature/s6-heuristica`; `s6/painel/` consertado, com os commits dos consertos; `s6/ACHADOS.md` com 8 ou mais linhas e as notas; `REL_HEURISTICA.md` na raiz com 5 ou mais problemas, sendo 2 de acessibilidade e 1 de SPA, gravidade em todos, prints visíveis e o resumo; dois commits de correção no `frontend/`; nota do Lighthouse antes e depois. O professor vai abrir o seu frontend e fazer o teste do Tab.

## Como entregar

Cole no Google Classroom o **link do pull request** (exemplo: `https://github.com/SEU-USUARIO/progweb-p1-nome-sobrenome/pull/6`) e clique em **Entregar**. Prazo: **quinta-feira, 23h59**. A aula serve para fazer a Parte A inteira e começar a Parte B; quem não terminar em sala fecha até o prazo.

Uso de IA: pode usar para tirar dúvida de HTML, CSS e ARIA. A **avaliação** é sua: o relatório descreve o que **você** viu na **sua** tela, com print.

---

# Problemas comuns

**A tela do painel fica vazia e o Console mostra erro de CORS ou de módulo.**
Você abriu o `index.html` com duplo clique (`file://`). O navegador bloqueia `type="module"` nesse caso. Sirva por HTTP: `npx http-server -p 5500 -c-1`, dentro de `s6/painel`.

**A página aparece sem estilo nenhum.**
O Bootstrap vem da CDN: sem internet, ele não carrega. Se há internet, confira se o atributo `integrity` foi copiado inteiro; um caractere errado e o navegador recusa o arquivo.

**"Address already in use" na porta 5500.**
Outro servidor está usando a porta (talvez o do seu `frontend/`). Pare-o com Ctrl+C ou use outra: `npx http-server -p 5501 -c-1`.

**Mudei o arquivo e a tela não mudou.**
Recarregue sem cache: **Ctrl+Shift+R**. Confira se salvou o arquivo e se o servidor foi iniciado com `-c-1`.

**Não acho a aba Lighthouse.**
No DevTools, clique em `»` no fim da fila de abas. O Firefox não tem Lighthouse: use o Chrome ou o Edge.

**A minha nota é diferente da do tutorial.**
Confira: janela anônima, **Device: Desktop**, só *Accessibility* marcado. A nota também varia um pouco entre versões do Chrome. O que importa é a comparação antes e depois **na sua máquina**.

**O Lighthouse deu 100. Acabou?**
Não. Faça o teste do teclado. No Passo A7 o painel tem nota 100 e não dá para cadastrar ninguém sem mouse.

**Os prints não aparecem no relatório no GitHub.**
O caminho da imagem é relativo ao arquivo `.md`. Com o relatório na raiz e os prints em `docs/s6/`, use `![descrição](docs/s6/p1.png)`. Nomes de arquivo sem espaço e sem acento. Confira se a pasta `docs/s6` foi incluída no commit (`git status`).

**`gh: command not found`.**
Abra o PR pelo site (Passo B6).

**Fiz o merge sem querer.**
Avise o professor no comentário da atividade e poste o link do PR mesmo assim; ele continua visível como *Merged*.

**O backend do meu Projeto 1 não sobe.**
Veja as alternativas do Passo B1. O relatório não depende do backend perfeito: uma tela de erro mal explicada é um achado.

---

# Para ir além (opcional)

- **Ouça a sua página.** Ligue um leitor de tela e navegue com Tab: **Narrador** no Windows (Ctrl+Win+Enter), **VoiceOver** no macOS (Cmd+F5), **Orca** no Linux, ou o **NVDA**, gratuito, em nvaccess.org. Cinco minutos mudam a forma como você escreve HTML.
- **axe DevTools** (extensão gratuita da Deque): usa o mesmo motor do Lighthouse e explica cada regra com mais detalhe.
- **ASES** (asesweb.governoeletronico.gov.br): o avaliador de acessibilidade do governo federal, baseado no eMAG.
- **Desfazer em vez de confirmar:** troque o `confirm()` do Passo A8 por um aviso "Cliente Carla Dias removido. Desfazer", que recria o cliente se o usuário clicar em até 5 segundos.