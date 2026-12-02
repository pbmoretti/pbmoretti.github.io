# Save the Date · Andreza & Bruno 🤍

Save the date digital do casamento de **Andreza & Bruno**, marcado para **22 de maio de 2027**.

O convidado recebe um link pelo WhatsApp e vê um envelope branco, sobre um fundo verde-oliva, fechado com um selo que leva o monograma do casal. Ao tocar no selo, o envelope abre, o cartão sobe e aparece o save the date completo.

---

## Sumário

- [Como funciona](#como-funciona)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Identidade visual](#identidade-visual)
- [Textos do convite](#textos-do-convite)
- [Detalhes técnicos](#detalhes-técnicos)
- [Como publicar no GitHub Pages](#como-publicar-no-github-pages)
- [Como enviar pelo WhatsApp](#como-enviar-pelo-whatsapp)
- [Como fazer alterações](#como-fazer-alterações)
- [Histórico de criação](#histórico-de-criação)

---

## Como funciona

1. **Envelope fechado:** aparece o envelope com o selo do monograma e o nome do casal logo abaixo, com a instrução "Toque no selo para abrir".
2. **Abertura**, em sequência:
   - o selo some;
   - a aba do envelope abre;
   - o cartão sobe de dentro do envelope;
   - o envelope desaparece suavemente e o save the date aparece por inteiro.
3. **Save the date aberto:** mostra o monograma, os nomes, a data, a contagem regressiva, a mensagem do casal e o botão **Salvar na agenda**.
4. **Fechar e abrir de novo:** o link no fim da página faz a animação de volta. O cartão desce para dentro do envelope, a aba fecha e o selo volta para o lugar.

---

## Estrutura do projeto

```
savethedate-andreza-bruno/
├── index.html   → página completa (HTML, CSS, JavaScript e monograma embutido)
├── thumb.png    → imagem de prévia do link no WhatsApp (1200 × 630 px)
└── README.md    → esta documentação
```

A página não depende de nenhum serviço externo além das fontes do Google Fonts. O monograma está embutido no próprio `index.html`, convertido em base64, e não existe um arquivo de imagem separado para ele.

---

## Identidade visual

O visual acompanha o site oficial do casamento, que usa **branco e verde-oliva** como cores principais.

### Cores

| Uso | Cor | Código |
|---|---|---|
| Fundo (centro) | Verde-oliva | `#5a632c` |
| Fundo (bordas) | Verde-oliva escuro | `#3a4019` |
| Envelope (claro) | Branco quente | `#fbfbf7` |
| Envelope (sombra) | Branco esverdeado | `#ededE3` / `#dcdfcd` |
| Cartão | Branco | `#ffffff` |
| Texto principal | Oliva profundo | `#2e3418` |
| Texto secundário | Oliva suave | `#69713f` |
| Linhas finas | Oliva claríssimo | `#e2e5d4` |

As cores ficam reunidas em variáveis CSS no começo do arquivo (`:root`). Para mudar a paleta inteira, basta alterar essas variáveis.

### Fontes (Google Fonts)

| Fonte | Onde é usada |
|---|---|
| **Pinyon Script** | Nomes "Andreza" e "Bruno", assinatura "Com carinho" e nome no envelope |
| **Bodoni Moda** | "Save the date", data, "&" e frase de destaque |
| **Jost** | Textos corridos, contagem regressiva e botão |

### Monograma

- Brasão com as iniciais **AB**, o mesmo do convite oficial.
- **Regra: usar sempre em preto.**
- Aparece em três lugares: no selo do envelope, no cartão que sai do envelope e no topo do save the date.

---

## Textos do convite

**Cabeçalho**
> Save the date
> *Andreza & Bruno*
> 22 de Maio de 2027

**Mensagem**
> **Enfim, a data está escolhida!**
> Estamos cuidando de cada detalhe com muito carinho para que esse dia seja inesquecível e gostaríamos muito de ter você conosco ♡

**Rodapé**
> O convite oficial, com todos os detalhes, chega em breve.
>
> *Com carinho,*
> *Andreza & Bruno*

Por decisão do casal, o **local** e o **horário** não aparecem no save the date. Eles ficam para o convite oficial.

---

## Detalhes técnicos

### Contagem regressiva
- Conta até **22/05/2027 às 16h**, o horário de início da cerimônia, no horário de Brasília (`-03:00`).
- Mostra **dias, horas e minutos** e se atualiza a cada 10 segundos.
- Usa o relógio do celular de quem abre a página.

```js
const target = new Date('2027-05-22T16:00:00-03:00');
```

### Botão "Salvar na agenda"
- Abre o Google Agenda com o evento **"Casamento Andreza & Bruno"** já preenchido.
- O evento ocupa o **dia inteiro** (22/05/2027), sem horário.

### Animação
- Feita só com CSS (transições e `rotateX` em 3D) e JavaScript puro, sem bibliotecas.
- Uma sequência de etapas controla a abertura e o fechamento: `s-seal` → `s-flap` → `s-back` → `s-card` → `gone`.
- Respeita a configuração de **movimento reduzido** do celular (`prefers-reduced-motion`).

### Prévia no WhatsApp (Open Graph)
O `index.html` tem as tags que geram a prévia do link, com título, descrição e imagem:

```html
<meta property="og:title" content="Andreza & Bruno · Save the Date">
<meta property="og:image" content="https://pbmoretti.github.io/savethedate-andreza-bruno/thumb.png">
<meta property="og:url" content="https://pbmoretti.github.io/savethedate-andreza-bruno/">
```

> Publicado em https://pbmoretti.github.io/savethedate-andreza-bruno/ (pasta `savethedate-andreza-bruno/` do repositório `pbmoretti.github.io`). Se o endereço mudar, atualize essas tags, ou a imagem do envelope some da prévia do WhatsApp.

### Compatibilidade
- Feito primeiro para celular (Android e iPhone), mas também funciona no computador.
- Não precisa instalar nada nem fazer login para abrir.

---

## Como publicar no GitHub Pages

1. No GitHub, clique em **"+" → New repository**.
2. Em **Repository name**, coloque `savethedate-andreza-bruno`, marque **Public** e clique em **Create repository**.
3. Clique em **uploading an existing file**, envie `index.html`, `thumb.png` e `README.md`, e clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em **Branch**, escolha `main` e a pasta `/(root)`, e clique em **Save**.
5. Espere de 1 a 2 minutos. O site fica disponível em:

```
https://pbmoretti.github.io/savethedate-andreza-bruno/
```

---

## Como enviar pelo WhatsApp

Mensagem sugerida:

> Com muita alegria, queremos dividir com você uma novidade muito especial 🤍
>
> Preparamos um envelope só para você. Toque para abrir:
> https://pbmoretti.github.io/savethedate-andreza-bruno/
>
> Com carinho,
> Andreza & Bruno

**Dicas**
- Antes de mandar para os convidados, mande o link para você mesma e confira a prévia.
- Para enviar para muitos contatos de uma vez, use uma **lista de transmissão**. Cada pessoa recebe a mensagem individualmente, mas só quem tem o seu número salvo na agenda recebe.
- Existe também uma versão em **vídeo** (`save-the-date-andreza-bruno.mp4`, 10 s, vertical 1080 × 1920), que toca direto na conversa, sem abrir link.

---

## Como fazer alterações

Todas as alterações são feitas no `index.html`. Depois de editar, envie o arquivo de novo para o repositório (**Add file → Upload files**). O site se atualiza sozinho em cerca de 1 minuto, e o link continua o mesmo.

| Quero mudar… | Onde procurar no `index.html` |
|---|---|
| Cores | Variáveis no `:root`, no início do `<style>` |
| Nomes | `<h1>Andreza<em>&amp;</em>Bruno</h1>` |
| Data exibida | `<p class="date">22 <i>de</i> Maio <i>de</i> 2027</p>` |
| Mensagem | `<p class="msg">…</p>` |
| Rodapé | `<p class="foot">…</p>` e `<p class="sign">…</p>` |
| Data da contagem | `new Date('2027-05-22T16:00:00-03:00')` |
| Evento da agenda | Link `calendar.google.com` no botão "Salvar na agenda" |
| Prévia do WhatsApp | Tags `og:` no `<head>` e o arquivo `thumb.png` |

---

## Histórico de criação

O save the date foi criado em **1º de dezembro de 2026**, num processo de idas e vindas com o casal:

1. **Primeira versão:** envelope que abre ao toque, em bordô e rosa antigo, com um monograma provisório.
2. **Correção da animação:** o cartão estava ficando escondido atrás da aba do envelope.
3. **Monograma oficial:** entrou o brasão AB, sempre em preto, e o selo de cera foi trocado por um selo branco.
4. **Cores do casamento:** a paleta passou para **branco e verde-oliva**, para combinar com o site oficial.
5. **Tipografia:** os nomes passaram para a fonte caligráfica Pinyon Script.
6. **Data:** passou a ser escrita por extenso, "22 de Maio de 2027", sem o dia da semana.
7. **Contagem regressiva:** foi para logo abaixo da data e passou a contar até as 16h, início da cerimônia.
8. **Mensagem:** foi escolhida "Enfim, a data está escolhida!" e o texto seguinte foi ajustado.
9. **Ajustes finais:** saíram o botão do site e o "Contamos com vocês!", e o envelope ganhou uma imagem de prévia para o WhatsApp.
10. **Abertura e fechamento:** a animação foi refeita em etapas, para o envelope abrir e fechar de forma natural.
11. **Versão independente:** a página virou um HTML autônomo, com o monograma embutido, pronto para o GitHub Pages, e ganhou também uma versão em vídeo.

---

Feito com carinho para o grande dia. 🤍
*Andreza & Bruno · 22.05.2027*
