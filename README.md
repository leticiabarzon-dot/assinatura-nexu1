# Assinatura Nexu Consultoria — Gerador HTML clicável

Gerador oficial da assinatura de e-mail da equipe Nexu Consultoria.
Cada pessoa preenche **Nome**, **Função** e **Telefone**, copia o HTML gerado e cola na assinatura do Gmail — com **WhatsApp, site e redes sociais clicáveis**.

![Prévia](assets/screenshots/preview.png)

---

## Estrutura do repositório

```
.
├── index.html                          ← Gerador (página única)
├── README.md
└── assets/
    ├── sig-base-4x.png                 ← Arte premium 4x retina (referência/backup)
    ├── logos/
    │   ├── nexu-n-dourado.png          ← "N" metálico (usado na assinatura)
    │   ├── nexu-n-dourado.svg
    │   ├── nexu-wordmark.png           ← NEXU CONSULTORIA (usado na assinatura)
    │   └── nexu-wordmark.svg
    ├── icones/                         ← Ícones linha fina (SVG + PNG)
    │   ├── whatsapp.{svg,png}          ← Linha de telefone
    │   ├── site.{svg,png}              ← Linha de site
    │   ├── localizacao.{svg,png}       ← Linha de cidade
    │   ├── linkedin.{svg,png}          ← Botão social clicável
    │   ├── instagram.{svg,png}         ← Botão social clicável
    │   └── facebook.{svg,png}          ← Botão social clicável
    └── screenshots/
        └── preview.png
```

---

## O que o gerador faz

1. A pessoa abre a página, preenche **Nome**, **Função** e **Telefone**.
2. Vê o **preview ao vivo** da assinatura.
3. Clica em **Copiar HTML** e cola direto no campo de assinatura do Gmail.
4. Tudo o que é link **clica de verdade**: WhatsApp, site, LinkedIn, Instagram, Facebook.
5. O texto (nome, função, telefone, contatos) é **HTML real** — selecionável e indexável.

---

## Como hospedar no GitHub Pages

1. **Crie um repositório** no GitHub (ex.: `assinatura-nexu`).
2. **Suba os arquivos** desta pasta para a raiz:
   - Via interface: **Add file → Upload files**, arraste tudo, commit.
   - Via terminal:
     ```bash
     git clone https://github.com/SEU_USUARIO/assinatura-nexu.git
     cd assinatura-nexu
     # copie index.html, README.md e a pasta assets/ para cá
     git add .
     git commit -m "Setup gerador de assinatura"
     git push
     ```
3. **Ative o GitHub Pages**:
   - **Settings → Pages**.
   - **Source**: Deploy from a branch.
   - **Branch**: `main`, pasta `/ (root)`. Salve.
   - URL pública em 1-2 minutos:
     ```
     https://SEU_USUARIO.github.io/assinatura-nexu/
     ```
4. **Distribua o link** para a equipe.

---

## Como o time usa

1. Abre o link do GitHub Pages.
2. Preenche os 3 campos.
3. Clica em **Copiar HTML**.
4. No Gmail: Configurações → Ver todas → **Assinatura** → cola (Ctrl+V / Cmd+V).
5. Salva.

> **Importante:** as imagens da assinatura (logos e ícones) são carregadas das URLs públicas do seu GitHub Pages. O repositório precisa permanecer ativo. Se trocar de host, atualize as URLs no `index.html`.

---

## Por que HTML em vez de PNG?

A versão em **PNG** (imagem) tem visual mais elaborado (gradiente, textura, brilho metálico), mas **nenhum elemento clica** — é só pixel. A versão em **HTML** preserva 90% do visual e ganha:

- Cada link clica de verdade (WhatsApp, site, 3 redes).
- Texto selecionável e indexável.
- Acessibilidade para leitores de tela.
- Tradutores automáticos funcionam (Google Translate).
- Sem texturas e brilhos (efeitos que CSS de e-mail não renderiza).

Para uso interno onde tudo precisa ser clicável, **HTML é o caminho certo**. O PNG fica como alternativa para casos especiais (cartão de visita, banner).

---

## Personalização

### Alterar links das redes sociais

No `index.html`, edite as URLs dentro do bloco `LINKS`:

```javascript
const LINKS = {
  LI: "https://www.linkedin.com/...",
  IG: "https://www.instagram.com/nexuconsultoria/",
  FB: "https://www.facebook.com/nexuconsultoria/?locale=pt_BR"
};
```

### Alterar dados fixos (site, localização)

Procure por `www.nexuconsultoria.com.br` e `São Paulo, SP` dentro de `buildHTML(...)` e troque pelos novos valores.

### Trocar logo, wordmark ou ícones

Substitua os arquivos correspondentes em `assets/logos/` ou `assets/icones/` mantendo os mesmos nomes. As referências no `index.html` são automáticas.

---

## Especificações técnicas

| | |
|---|---|
| Largura da assinatura | 600 px (padrão de e-mail) |
| Fontes | Plus Jakarta Sans (800/700) · Inter (400) |
| Fonte fallback | Arial / Helvetica (Outlook/Gmail) |
| Paleta principal | Navy `#001949` · Dourado `#FFD467` · Branco `#FFFFFF` |
| Compatibilidade | Gmail · Outlook · Apple Mail · Thunderbird |
| Hospedagem | Estática (GitHub Pages, Netlify, Vercel) |
| Backend | Nenhum — 100% client-side |
| Custo | $0 |

---

## Domínio próprio (opcional)

Para usar `assinatura.nexuconsultoria.com.br`:

1. No registrador do domínio, adicione um CNAME apontando para `SEU_USUARIO.github.io`.
2. No repositório, **Settings → Pages → Custom domain**, informe o domínio.
3. Marque **Enforce HTTPS**.

---

## Licença

Uso interno Nexu Consultoria. Assets de marca são propriedade da Nexu Consultoria.
