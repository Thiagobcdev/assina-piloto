# Snippets de assinatura para web (TC-2026-0001)

Gerado pelo kit `assina`. Os arquivos HTML detectados no projeto (raiz, `public/`, `src/`) recebem
automaticamente os blocos abaixo. Em frameworks com componentes, copie os trechos manualmente.

## HTML puro

Bloco no `<head>` (antes de `</head>`):

```html
<!-- assina:v1 · TC-2026-0001 · fingerprint SHA256:Zsdbqzg6yTJI38PLMtTRVNEy453RyCHQEhpYooAVoAU= -->
<meta name="author" content="Thiago Barreto Clemente">
<meta name="assina:id" content="TC-2026-0001">
<meta name="assina:fingerprint" content="SHA256:Zsdbqzg6yTJI38PLMtTRVNEy453RyCHQEhpYooAVoAU=">
<meta name="assina:verificacao" content="https://thiagobcdev.github.io/verificar?id=TC-2026-0001">
<script type="application/ld+json">{"@context":"https://schema.org","@type":"CreativeWork","name":"Piloto assina","identifier":"TC-2026-0001","author":{"@type":"Person","name":"Thiago Barreto Clemente","url":"https://thiagobcdev.github.io"},"copyrightHolder":{"@type":"Person","name":"Thiago Barreto Clemente","url":"https://thiagobcdev.github.io"},"dateCreated":"2026-12-17T00:00:00.000Z","url":"https://thiagobcdev.github.io/assina-piloto/"}</script>
```

Bloco no fim do `<body>` (antes de `</body>`):

```html
<footer data-assina-id="TC-2026-0001" style="margin-top:2rem;padding:1rem;text-align:center;font-size:0.85rem;opacity:0.85">
  Desenvolvido por <a href="https://thiagobcdev.github.io" rel="author">Thiago Barreto Clemente</a> · <a href="https://thiagobcdev.github.io/verificar?id=TC-2026-0001">TC-2026-0001</a>
</footer>
```

## React / Next.js (App Router ou Pages Router)

Coloque no componente de layout raiz:

```tsx
const assinaturaMeta = {
  "id": "TC-2026-0001",
  "fingerprint": "SHA256:Zsdbqzg6yTJI38PLMtTRVNEy453RyCHQEhpYooAVoAU=",
  "verificacao": "https://thiagobcdev.github.io/verificar?id=TC-2026-0001",
  "autor": "Thiago Barreto Clemente",
  "site": "https://thiagobcdev.github.io"
};

// No <head> (ou via metadata/metadataBase): tags <meta name="author">, <meta name="assina:*">
// e <script type="application/ld+json"> com JSON-LD de autoria.
// No rodape do layout:
export function AssinaturaFooter() {
  return (
    <footer style={{ marginTop: "2rem", padding: "1rem", textAlign: "center", fontSize: "0.85rem", opacity: 0.85 }}>
      Desenvolvido por <a href={assinaturaMeta.site} rel="author">{assinaturaMeta.autor}</a> ·{" "}
      <a href={assinaturaMeta.verificacao}>{assinaturaMeta.id}</a>
    </footer>
  );
}
```

## Vue / Nuxt

```vue
<template>
  <footer class="assina-footer">
    Desenvolvido por <a :href="site" rel="author">{{ autor }}</a> · <a :href="verificacao">{{ id }}</a>
  </footer>
</template>
<script setup>
const site = "https://thiagobcdev.github.io";
const autor = "Thiago Barreto Clemente";
const id = "TC-2026-0001";
const verificacao = "https://thiagobcdev.github.io/verificar?id=TC-2026-0001";
</script>
```

No Nuxt, adicione as meta tags em `app.head` / `useHead`.

## Astro

```astro
---
const assinatura = {"id":"TC-2026-0001","autor":"Thiago Barreto Clemente","site":"https://thiagobcdev.github.io","verificacao":"https://thiagobcdev.github.io/verificar?id=TC-2026-0001"};
---
<meta name="author" content={assinatura.autor} />
<meta name="assina:id" content={assinatura.id} />
<meta name="assina:fingerprint" content="SHA256:Zsdbqzg6yTJI38PLMtTRVNEy453RyCHQEhpYooAVoAU=" />
<link rel="author-signature" href="/.well-known/assinatura.json" />
<footer>Desenvolvido por <a href={assinatura.site}>{assinatura.autor}</a> · <a href={assinatura.verificacao}>{assinatura.id}</a></footer>
```
