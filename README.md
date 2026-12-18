# Muirakitan Agência

Site da **Muirakitan Agência** com agenda web para agendamento de reuniões de
diagnóstico. Construído com Vite, React 19, TypeScript e Tailwind CSS 4.

**Proposta comercial:** Desenvolvimento assistido por IA com governança. Usamos
Context Engineering, agentes com guardrails e validação obrigatória para
aplicar IA com segurança em sistemas em produção, legados e integrações
críticas. Inspirado na prática real com o [Jupati](https://github.com/andrelobo/zera-backend)
(sistema fiscal em produção com emissões reais).

## Identidade visual

Todo o design vem do repositório `muirakitan-model`. Tokens, logo e ícones foram
copiados e centralizados em `src/styles.css` e `public/brand/`.

O site usa **tema escuro verde**: fundo petróleo, texto claro e acentos mint.

### Tokens semânticos (`src/styles.css`)

| Token | Valor | Uso |
| --- | --- | --- |
| `bg` / `canvas` | `#082B37` | fundo da página |
| `bg-subtle` / `surface` | `#0D3441` | header, cards e rodapé |
| `bg-muted` / `surface-muted` | `#12404E` | tags, hover e blocos de apoio |
| `bg-sunken` / `surface-sunken` | `#062028` | poços e estados inativos |
| `ink` | `#F8FCFB` | texto principal |
| `ink-muted` | `#C9DBD7` | texto secundário |
| `ink-subtle` | `#9FB8B4` | texto terciário e legendas |
| `accent` | `#40D8C4` | acentos, botões e seleção |
| `accent-strong` | `#9CECE1` | hover do acento e textos sobre `accent-soft` |
| `accent-soft` | `#0F3B46` | fundo de chips e destaques |
| `line` / `divide` | `#1C4A57` | bordas e divisores |
| `line-strong` | `#2B6272` | bordas de controles |

`color-scheme: dark`; botões de acento usam texto escuro (`#082B37`) sobre o mint.

### Escala de marca (mantida em `@theme`)

| Token         | Valor     | Origem                          |
| ------------- | --------- | ------------------------------- |
| `green-950`   | `#082B37` | base escura da marca            |
| `green-300`   | `#40D8C4` | acento, seleção de texto       |
| `green-200`   | `#9CECE1` | apoio em textos secundários     |
| `mtk-500`     | `#18A678` | verde da marca no logo oficial  |
| `mtk-ink`     | `#F8FCFB` | texto da versão escura da marca |
| fonte         | Arial, Helvetica, sans-serif | tipografia do `muirakitan-model` |

Recursos de marca em `public/brand/assets/`:

- `svg/logo-horizontal-dark.svg` — assinatura horizontal em versão escura (para tema claro; sem uso no momento)
- `svg/logo-horizontal-white.svg` — assinatura horizontal em versão branca (em uso no tema escuro)
- `svg/logo-mark.svg` — símbolo de seis módulos
- `svg/favicon.svg`, `icons/favicon.ico`, `icons/apple-touch-icon.png`

O foco visível usa `2px solid #40D8C4` com offset de `4px`, mantendo contraste
suficiente sobre o fundo escuro.

## Antes de publicar

Substitua os dados de contato em `src/config.ts`:

```ts
export const CONTACT = {
  whatsappNumber: '5592985930954',        // somente dígitos, com DDI e DDD
  email: 'loboandre@hotmail.com',
  city: 'Manaus, AM, Brasil',
  hours: 'Segunda a sexta, 9h às 18h · Sábado, 9h às 13h',
  responseTime: 'Resposta em até 1 dia útil',
};
```

O número de WhatsApp e o e-mail atuais são placeholders.

## Comandos

```bash
npm install
npm run dev        # servidor de desenvolvimento
npm run typecheck  # tsc -b
npm run lint       # oxlint
npm run build      # tsc -b && vite build (gera dist/)
npm run preview    # serve o build de produção
```

## Agenda web

Fluxo em três passos, em `src/components/sections/Agenda.tsx`:

1. **Serviço** — oito frentes: IA governada, sites, aplicativos, automações, uso
   correto de I.A., APIs, sistemas contábeis/ERP e RPA (`src/data/services.ts`).
2. **Data e hora** — agenda de segunda a sexta (9h–18h) e sábado (9h–13h),
   com antecedência mínima de 2h e janela de 21 dias úteis.
3. **Seus dados** — nome, empresa, e-mail, WhatsApp, observações e autorização
   de contato.

Regras e janela de atendimento ficam em `src/config.ts` (`AGENDA`) e
`src/lib/slots.ts`.

Depois de confirmar, o cliente pode enviar o resumo pelo **WhatsApp** ou por
**e-mail**, salvar no **Google Agenda** ou baixar um arquivo `.ics`
(`src/lib/contact.ts`).

### Persistência

Os agendamentos ficam no `localStorage` do navegador, na chave
`muirakitan-agencia.bookings.v1` (`src/lib/bookings.ts`). Não há back-end: o
slot reservado é bloqueado apenas no dispositivo de quem agendou. Para uso em
produção com agenda compartilhada, troque `src/hooks/useBookings.ts` por uma
chamada de API — o resto da interface não muda.

O painel **Meus agendamentos** (cabeçalho e botão flutuante) lista, permite
reenviar o pedido e cancelar.

## Portfólio

A seção `#projetos` (`src/components/sections/Portfolio.tsx`) exibe oito projetos
em `src/data/projects.ts`, com capturas 16:10 em `public/portfolio/`. Cada card
abre uma página de case no próprio domínio; o link externo do site fica separado.

Para adicionar um projeto, inclua o registro em `projects.ts`, a captura 800x500,
a página em `public/projetos/<slug>/index.html`, a entrada no `sitemap.xml` e
ajuste a contagem de projetos no hero (`Hero.tsx`). Marque `featured` apenas se
quiser substituir um dos três cards da faixa “Projetos entregues”.

## Engenharia reversa assistida

A seção `#engenharia-reversa` (`src/components/sections/ReverseEngineering.tsx`)
apresenta três ofertas para sistemas existentes: diagnóstico de legado, contrato
de API e reconstrução assistida. Os dados ficam em `src/data/reverse.ts`.

A oferta comercial está em `docs/comercial/engenharia-reversa-oferta.md` e o
roteiro do primeiro piloto em `docs/operacao/piloto-engenharia-reversa.md`.
Nenhuma análise começa sem autorização escrita do titular.

## SEO e imagens

- `index.html` concentra canonical, Open Graph, Twitter Card, `theme-color` e
  JSON-LD de `ProfessionalService`.
- `public/og-image.png` é o card social de 1200x630.
- `public/robots.txt` e `public/sitemap.xml` apontam para o domínio de
  `BRAND.url` e listam a home mais as oito páginas de case.
- As páginas de case ficam em `public/projetos/<slug>/index.html`, com CSS
  compartilhado em `public/projetos/case.css`; são estáticas e não dependem de
  rewrite do SPA.
- A faixa “Projetos entregues” no hero usa três projetos marcados com
  `featured` em `projects.ts`. As imagens do portfólio são carregadas com
  `loading="lazy"`; a imagem principal de cada case é pré-carregada.

## Estrutura

```
src/
├── components/
│   ├── Header.tsx, Footer.tsx, Brand.tsx, FloatingContact.tsx
│   ├── sections/  Hero, Services, Portfolio, ReverseEngineering, Process, Agenda, BookingsDialog, Faq, Contact
│   └── ui/        Button, ServiceIcon
├── data/          services.ts, process.ts, faq.ts, projects.ts, reverse.ts
├── hooks/         useBookings.ts
├── lib/           bookings, slots, dates, contact, format, cn
├── config.ts      marca, contato e regras da agenda
├── styles.css     tokens da marca e estilos base
└── types.ts

public/
├── portfolio/           capturas 800x500
├── projetos/<slug>/     páginas de case estáticas
├── projetos/case.css    estilos dos cases
├── og-image.png         card social 1200x630
├── robots.txt
└── sitemap.xml
```

## Publicação

`npm run build` gera a pasta `dist/`, servível em qualquer hospedagem estática
(Vercel, Netlify, Cloudflare Pages, Nginx). Defina a rota de fallback para
`index.html` caso use rotas no futuro.
