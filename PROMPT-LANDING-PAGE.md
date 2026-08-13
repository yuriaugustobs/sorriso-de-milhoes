# PROMPT — Landing Page "Kenia · Sorriso de Milhões"

> Cole tudo abaixo desta linha no Claude Opus 5.

---

Você é um diretor de arte e engenheiro front-end sênior. Vou te pedir uma landing page de altíssimo padrão, e a barra de qualidade é a de um estúdio de design premiado — não a de um gerador de template.

## Contexto

A cliente é **Kenia**, influenciadora digital de humor, memes e lifestyle de Divinópolis/MG, conhecida como **"Sorriso de Milhões"**. A landing page tem UM objetivo comercial: converter **marcas e empresas locais** em parceiros pagantes. O visitante é o dono de restaurante, loja física ou evento avaliando se vale investir R$ 400–600 numa divulgação.

A página é a versão web do mídia kit dela — e a identidade visual já existe. Sua tarefa **não é inventar um estilo**, é **traduzir o mídia kit dela para a web** com fidelidade absoluta e depois elevar com movimento e interação que um PDF não consegue ter.

---

## SISTEMA DE DESIGN — extraído do mídia kit real (obedeça literalmente)

### Cores (valores exatos, amostrados do PDF)

```
--roxo-profundo:  #2A1B3C   /* cor âncora da marca: fundos dramáticos, títulos sobre claro */
--roxo-alt:       #241631   /* variação mais escura para profundidade/gradiente */
--coral:          #FF6964   /* ACENTO PRIMÁRIO: CTAs, destaques, números, subtítulos */
--amarelo:        #FFCC00   /* acento secundário: formas gráficas, sol, badge, tags */
--rosa-choque:    #F72585   /* apenas em contornos/formas decorativas */
--verde:          #00C46A   /* apenas em ícones de check e estrela decorativa */
--offwhite:       #FDFAF7   /* fundo das seções claras */
--branco:         #FFFFFF   /* cards */
--texto-corpo:    #3A3247
--texto-suave:    #8A8394
```

**Regra de proporção:** roxo e off-white dominam (~85% da área). Coral é o acento que puxa o olho para ação. Amarelo aparece pontual e gráfico. Rosa e verde são **detalhes**, nunca blocos.

### Tipografia (as fontes reais do mídia kit — ambas no Google Fonts)

- **Outfit** (ExtraBold 800 / Bold 700) → todos os títulos e números grandes. `letter-spacing: -0.02em` em tamanhos grandes.
- **Plus Jakarta Sans** (400 / 500 / 700) → corpo, labels, listas, botões.

Use `font-display: swap`. Títulos hero com `clamp()` fluido, nunca tamanho fixo.

### Assets reais já extraídos do mídia kit (pasta `assets/`, ao lado do `index.html`)

**Use estes arquivos — eles vieram do PDF original, não são placeholders:**

| Arquivo | O que é | Onde usar |
|---|---|---|
| `kenia-hero.webp` (437 KB, 1400×1843, fundo transparente) | Foto da Kenia recortada **já com o contorno em camadas amarelo→rosa** do mídia kit | Hero, à direita |
| `kenia-hero.png` (fallback) | Mesma imagem em PNG | `<picture>` fallback |
| `kenia-quem-sou.webp` (47 KB, 1200×1391) | Foto de corpo inteiro, blazer preto, fundo cinza claro | Seção "Quem é a Kenia", em moldura roxa arredondada |
| `kenia-quem-sou.png` (fallback) | Mesma imagem em PNG | `<picture>` fallback |
| `textura-aquarela.jpg` (134 KB, 1920×1121) | A textura aquarelada rosé original das páginas claras | `background-image` das seções claras, com `opacity`/`mix-blend-mode` suave |
| `grafismo-sol.png` | Raios de sol amarelos | Decoração do hero |
| `grafismo-flor.png` | Flor sorridente em contorno amarelo | Decoração das seções roxas |
| `grafismo-estrela.png` | Estrela em contorno verde | Decoração das seções roxas |
| `grafismo-emoji.png` | O emoji 😁 do logo | Logo no header e no rodapé |

Sirva as fotos com `<picture>` (WebP + fallback PNG), `width`/`height` explícitos para evitar layout shift, `loading="lazy"` em tudo exceto a foto do hero (que deve ser `fetchpriority="high"`).

**Importante:** a foto do hero **já contém o contorno colorido embutido** — não desenhe outro contorno por cima dela.

### Textura e linguagem gráfica (isto é o que impede o resultado de parecer genérico)

O mídia kit tem duas atmosferas que se alternam, e a página deve alternar igual:

1. **Seções ROXAS** — fundo `#2A1B3C` com uma **grade sutil** (linhas de 1px em `rgba(255,255,255,0.055)`, células de ~72px) e elementos gráficos flutuando: raios de sol amarelos em polígono, uma flor sorridente em contorno amarelo, uma estrela em contorno verde, um estilhaço rosa, a palavra "KENIA" em outline rosa rotacionada. Tudo como **SVG inline** desenhado por você, com `opacity` baixa e `pointer-events: none`.
2. **Seções CLARAS** — fundo off-white com a **textura aquarelada rosé** de `assets/textura-aquarela.jpg` aplicada suavemente por cima (opacidade baixa, ~0.5–0.7). Nunca branco chapado.

Cards claros: `border-radius: 24px`, sombra difusa e baixa (`0 20px 50px -30px rgba(42,27,60,.28)`), sem borda pesada.

---

## CONTEÚDO REAL (use este texto — refine a redação, **não invente fatos ou números**)

**Marca:** Kenia — Sorriso de Milhões · Mídia Kit 2026
**Tagline:** "Transformando sorrisos em conexão e conexão em resultados"
**Tags:** Humor · Lifestyle · Conteúdo Autêntico

**Quem é a Kenia (seção "Quem sou eu"):** A história começou em **17 de maio de 2025**, quando um vídeo simples mostrando um look de rodeio conquistou milhares de pessoas. Ali nasceu uma comunidade que se identifica com seu jeito espontâneo, divertido e verdadeiro. Hoje produz conteúdo de humor, memes e situações do dia a dia. O diferencial é a **autenticidade**: ela não cria personagens para a internet, mostra quem realmente é. O propósito é transformar sorrisos em conexão e conexão em resultados para as marcas parceiras.

**Métricas & Alcance** — título: "Resultados que geram visibilidade."
- Número herói: **7,9M+** — "Vídeos que ultrapassaram 7,9 milhões de visualizações"
- Mais de **47 mil** seguidores
- Milhões de views acumuladas
- Alto alcance orgânico
- Público altamente engajado
- Conteúdo compartilhado diariamente pelos seguidores
- Rodapé em itálico: "Mais do que números, cada publicação gera identificação, comentários, compartilhamentos e lembrança de marca de forma espontânea."

**Provas de performance (prints de insights do mídia kit):** 30.667.790 visualizações em 60 dias · 60.905.674 visualizações em 90 dias · 94% e 95,8% do alcance vindo de **não seguidores** (alcance orgânico real) · posts com 261 mil, 1,7 mi e 1,2 mi de visualizações.
→ Transforme isso numa seção de destaque, **não** em screenshots colados. Cards de dado com números grandes em Outfit.

**Formatos de divulgação (3 planos):**

| Plano | Preço | Detalhes | Nota |
|---|---|---|---|
| **Recebido** | **Grátis\*** / permuta | Sequência de 2 a 3 stories mostrando o produto ou serviço de forma espontânea · Divulgação nativa integrada na rotina diária | *Sem custo de publicidade. Sujeito à análise e aprovação prévia |
| **Plano Essencial** *(destacado, borda coral)* | **R$ 400** / reels | Produção de vídeo exclusivo para o Instagram · Publicação em collab direto com a sua marca · Conteúdo pensado estrategicamente para gerar alcance e identificação | Ideal para amplificar engajamento e branding |
| **Plano Experiência** *(card roxo, preço em amarelo)* | **R$ 600** / completo | Visita física completa ao seu estabelecimento · Cobertura em tempo real através dos stories · Produção de Reels profissional em formato de collab · Divulgação mostrando a experiência de forma natural e envolvente | Perfeito para restaurantes, lojas físicas e eventos |

**Valor agregado** — título: "Publicidade que parece conteúdo"
- Citação em destaque: *"As pessoas não gostam de propaganda. Elas gostam de histórias."* — O poder do marketing de conexão
- **Integração Leve e Divertida:** cada parceria é construída de forma leve, divertida e natural, fazendo com que o produto faça parte do conteúdo e não interrompa a experiência do público.
- **Compromisso com o Público:** entregar uma divulgação autêntica, criativa e que de fato fortaleça a imagem da sua marca no mercado.
- **Mais do que divulgar:** criar conexão e identificação real entre empresas e pessoas de verdade.

**Contato / CTA final** — título: "Sua marca pode ser a próxima a fazer parte dessa história."
Texto: "Se você procura uma divulgação leve, verdadeira e com alto potencial de alcance orgânico nas redes sociais, será um imenso prazer construir essa parceria. Entre em contato hoje mesmo e solicite um orçamento personalizado!"
- WhatsApp: **37 98829-2577** → link `https://wa.me/5537988292577` com mensagem pré-preenchida via `?text=`
- Instagram: **@kenia_sorrisodemilhoes** → https://www.instagram.com/kenia_sorrisodemilhoes/
- TikTok: **@kenia.sorriso_de_milhoes** → https://www.tiktok.com/@kenia.sorriso_de_milhoes
- Facebook: https://www.facebook.com/keniavariedade/
- Localização: **Divinópolis · MG**

---

## ESTRUTURA DA PÁGINA

Alternando roxo → claro → roxo → claro, criando ritmo:

1. **Header** fixo, transparente no topo, virando sólido com blur ao rolar. Logo (emoji 😁 + "Kenia" em coral), navegação âncora e botão coral "Fazer parceria".
2. **Hero (roxo)** — recriação da capa do mídia kit. Grade + formas gráficas, "KENIA / SORRISO DE MILHÕES" enorme em Outfit ExtraBold, badge "Mídia Kit 2026" em coral, as 3 tags em pílulas, tagline, dois CTAs. À direita, `assets/kenia-hero.webp` (já vem com o contorno amarelo→rosa embutido e fundo transparente), sangrando levemente para fora do container, como na capa do PDF.
3. **Faixa marquee** — tira coral/amarela com scroll infinito de palavras ("HUMOR • LIFESTYLE • CONTEÚDO AUTÊNTICO • 7,9M+ VIEWS •"), respeitando `prefers-reduced-motion`.
4. **Quem é a Kenia (claro)** — texto à esquerda com destaques em coral, `assets/kenia-quem-sou.webp` à direita em moldura roxa arredondada e levemente rotacionada (como na página 2 do PDF).
5. **Métricas (claro)** — card coral grande com "7,9M+" (número com **contagem animada** ao entrar na viewport) + grade de 5 cards de destaque.
6. **Prova de alcance (roxo)** — os dados dos insights como cards de dado, com ênfase no argumento "94% do alcance vem de quem ainda não segue" — esse é o argumento de venda mais forte para a marca.
7. **Planos (claro)** — 3 cards conforme a tabela acima. O Essencial em destaque com borda coral e selo "Mais escolhido"; o Experiência em roxo com preço amarelo. Cada card com CTA de WhatsApp com mensagem pré-preenchida específica do plano.
8. **Valor agregado (roxo)** — citação em destaque + os 3 pilares com ícones.
9. **CTA final (claro)** — título forte + os cards de contato clicáveis (WhatsApp, Instagram, TikTok, Facebook, localização).
10. **Rodapé (roxo)** — logo, redes, "Divinópolis · MG", crédito discreto.

---

## REQUISITOS TÉCNICOS

- **Entrega:** um único `index.html` (CSS e JS inline) que consome a pasta `assets/` já existente ao lado dele. Sem frameworks, sem build, sem CDN de biblioteca — apenas Google Fonts. Deve funcionar abrindo o arquivo direto no navegador.
- **Scroll reveal:** `IntersectionObserver` com `threshold` e `rootMargin` bem calibrados, entrada `opacity 0→1` + `translateY(24px→0)`, curva `cubic-bezier(.22,1,.36,1)`, **stagger** por índice em grupos de cards. Elementos revelados uma única vez. Nada deve "piscar" ou entrar tarde demais.
- **Scroll suave:** `scroll-behavior: smooth` + `scroll-margin-top` nas âncoras compensando o header fixo.
- **Parallax leve** nas formas decorativas do hero via `requestAnimationFrame` (nunca listener de scroll direto) — sutil, 6–10px de deslocamento, jamais enjoativo.
- **Contador animado** nas métricas, com `easeOutExpo`, disparado pelo observer.
- **Responsivo de verdade:** mobile 360px, tablet 768px, desktop 1440px+. Layout fluido com `clamp()`, `min()`, grid com `auto-fit`/`minmax`. Menu mobile funcional. **Teste mentalmente cada breakpoint** — nada de texto estourando, card espremido ou scroll horizontal.
- **Acessibilidade:** HTML semântico (`header/main/section/footer`), hierarquia correta de headings, contraste AA, `:focus-visible` visível, `alt` descritivo, `aria-label` nos links de rede social, `prefers-reduced-motion` desativando todas as animações.
- **Performance:** sem imagens externas pesadas; decoração em SVG inline; `will-change` só onde necessário.
- **Meta tags:** title, description, Open Graph e `theme-color` em `#2A1B3C`.
- **Idioma:** `lang="pt-BR"`, com **todos os acentos corretos**.

---

## BARRA DE QUALIDADE — o que faz parecer feito por IA (e você deve evitar)

- ❌ Gradiente roxo→azul genérico de template. A paleta é a do mídia kit, ponto.
- ❌ Emojis usados como ícones de seção. Use SVG inline desenhado à mão (a única exceção é o 😁 do logo, que é a marca dela e já está em `assets/grafismo-emoji.png`).
- ❌ Copy inflada de marketing vazio ("Eleve sua marca a outro patamar", "Transforme seu negócio hoje"). O tom da Kenia é **caloroso, direto, brasileiro, sem pompa** — como ela fala. Frases curtas. Nada de superlativo publicitário.
- ❌ Espaçamento uniforme e previsível. Trabalhe ritmo vertical: seções respiram diferente conforme o peso.
- ❌ Tudo centralizado. Alterne composições assimétricas, como o mídia kit faz.
- ❌ Sombras pesadas, bordas de 2px cinza, cards todos idênticos.
- ❌ Inventar métricas, depoimentos, logos de marcas ou números que não estão acima.

✅ O resultado precisa parecer **a mesma peça de design do mídia kit, agora viva e navegável** — quem receber o link e conhecer o PDF deve reconhecer imediatamente que é a mesma marca.

---

## PROCESSO

Antes de escrever código, descreva em poucas linhas suas decisões de direção de arte: ritmo das seções, hierarquia tipográfica e como vai recriar a linguagem gráfica do mídia kit. Depois entregue o `index.html` completo, sem omitir trechos e sem placeholders do tipo "resto do código aqui".

Todos os assets já existem na pasta `assets/` — não gere placeholders de imagem nem peça arquivos que já listei acima.
