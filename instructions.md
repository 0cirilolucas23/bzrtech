# BZR Tech — Landing Page

Landing page de página única para a BZR Tech, assistência técnica de iPhone que vai até o cliente e conserta o aparelho no local (dentro do carro). O único CTA do site é direcionar para o WhatsApp.

Site 100% estático (HTML + CSS + JS puro, sem build step, sem dependências de framework), pensado para deploy direto no Vercel via GitHub.

---

## 1. Como rodar localmente

Não precisa de instalação nem build. Duas opções:

**Opção A — abrir direto:**
Dá dois cliques no `index.html` e abre no navegador.

**Opção B — servidor local (recomendado, evita bugs de `file://` com fontes/CORS):**
```bash
# Python (já vem instalado na maioria dos sistemas)
python3 -m http.server 5500

# ou, se tiver Node instalado
npx serve .
```
Depois acesse `http://localhost:5500`.

---

## 2. Estrutura do projeto

```
bzrtech-site/
├── index.html      # site inteiro (HTML + CSS + JS no mesmo arquivo)
└── README.md        # este arquivo
```

Hoje tudo está num único arquivo (`index.html`) — CSS em `<style>` no `<head>`, JS em `<script>` no fim do `<body>`. Isso é proposital nessa fase de protótipo, pra ser fácil de mexer e visualizar. Se o projeto crescer, a sugestão de próximo passo é separar em:

```
├── index.html
├── /css
│   └── styles.css
├── /js
│   └── main.js
└── /assets
    └── /img
```

> **Nota:** o arquivo que você tem hoje provavelmente se chama `bzrtech-site.html`. Para o Vercel servir a página automaticamente na raiz do domínio (`seudominio.com/`), **renomeie para `index.html`** antes de subir.

---

## 3. Design tokens (paleta e tipografia)

Definidos como variáveis CSS no `:root`, no topo do `<style>`:

```css
--cobalt:      #0047FF   /* cor de destaque / CTAs / gradiente */
--cobalt-deep: #001C66   /* transição do gradiente azul */
--ice:         #F1F5F9   /* fundo claro do site */
--silver:      #D9D9D9   /* bordas/neutros em fundo escuro */
--midnight:    #121212   /* base preta: hero, vídeos, rodapé */
--graphite:    #6B7280   /* texto secundário/legendas */
```

**Tipografia:** Inter (corpo/UI) + Merriweather (itálico, usado como destaque pontual em palavras-chave dos títulos, ecoando o estilo do logo/tagline original "Reparo *Inteligente*").

- Corpo de texto: nunca abaixo de `1rem` (16px).
- Títulos (`h1`): `2rem` no mobile, `4rem` a partir de `768px`.
- Breakpoint principal do layout (grid do hero, header, rodapé etc.): `768px` (alinhado com a tipografia — corresponde à largura de um iPad em pé, então tablets já recebem o layout de desktop).

As fontes são carregadas via Google Fonts (`<link>` no `<head>`) — não precisa de nada local.

---

## 4. Status das seções

| Seção | Status |
|---|---|
| Preloader (logo em glass 3D) | ✅ Pronto |
| Header / nav | ✅ Pronto |
| Hero (mesh gradient + grid neon) | ✅ Pronto |
| Como funciona | ⏳ Placeholder — a detalhar |
| Serviços | ⏳ Placeholder — a detalhar |
| Fotos | ⏳ Placeholder — a detalhar |
| Vídeos (fundo preto) | ✅ Estrutura pronta, falta trocar placeholders pelos vídeos reais |
| Por que escolher a BZR Tech | ⏳ Placeholder — a detalhar |
| FAQ | ⏳ Placeholder — a detalhar |
| CTA final (container gradiente azul) | ✅ Pronto |
| Rodapé (fundo preto) | ✅ Pronto |

As seções marcadas como placeholder têm a classe `.ph-neutral` com o texto "seção a detalhar em seguida" — é só procurar por esse texto no arquivo pra achar onde continuar.

---

## 5. Coisas para trocar antes de publicar

Procure por estes pontos no `index.html`:

- [ ] Número real do WhatsApp — hoje os botões não têm `href`. Adicionar em todos os `<a class="btn">` relacionados a WhatsApp:
  ```html
  <a class="btn" href="https://wa.me/55XXXXXXXXXXX?text=Ol%C3%A1%2C%20vim%20do%20site" target="_blank" rel="noopener">
  ```
- [ ] Substituir os placeholders `FOTO · ...` e `VÍDEO · ...` pelas imagens/vídeos reais (tags `<img>` e `<video>`).
- [ ] Telefone e texto do rodapé (`(27) 9 9999-9999`) pelo número real.
- [ ] `<title>` e meta tags de SEO/Open Graph (ainda não foram adicionadas — ver seção 7).

---

## 6. Deploy — GitHub + Vercel

1. **Criar o repositório**
   ```bash
   git init
   git add .
   git commit -m "primeira versão do site BZR Tech"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/bzrtech-site.git
   git push -u origin main
   ```

2. **Importar no Vercel**
   - Entre em [vercel.com](https://vercel.com) e faça login com GitHub.
   - "Add New… → Project" → selecione o repositório `bzrtech-site`.
   - Framework Preset: **Other** (site estático, sem build).
   - Build Command: deixe **em branco**.
   - Output Directory: deixe **em branco** (ou `.`).
   - Clique em **Deploy**.

Como é HTML puro na raiz (`index.html`), o Vercel serve sem nenhuma configuração adicional. Qualquer novo `git push` na branch `main` gera um deploy automático.

3. **Domínio próprio (opcional)**
   No projeto → Settings → Domains → adicionar o domínio da BZR Tech e seguir as instruções de DNS que o Vercel mostra.

---

## 7. Próximos passos sugeridos

- Detalhar as seções pendentes (tabela da seção 4).
- Adicionar meta tags de SEO e Open Graph (título, descrição, imagem de compartilhamento).
- Adicionar favicon (hoje não existe nenhum).
- Trocar os placeholders de foto/vídeo por mídia real, com `loading="lazy"` nas imagens.
- Revisar acessibilidade: `alt` nas imagens, `aria-label` nos botões de ícone.
- Testar em dispositivo real (não só DevTools) antes de publicar.