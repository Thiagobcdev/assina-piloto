# Piloto assina

Projeto pessoal de exemplo para validar o fluxo completo do kit `assina` (identidade, templates, selagem, publicacao e verificacao publica).

- Site publicado: https://thiagobcdev.github.io/assina-piloto/
- Manifest selado: https://thiagobcdev.github.io/assina-piloto/.well-known/assinatura.json
- Verificador publico: https://thiagobcdev.github.io/verificar?id=TC-2026-0001

## Como verificar

1. Abra o verificador publico e informe `https://thiagobcdev.github.io/assina-piloto/`.
2. O resultado esperado e **VALIDO**, com assinatura Ed25519, hash do conteudo e duas ancoras independentes (GitHub Pages e GitLab Pages) confirmando o mesmo fingerprint.
3. Para verificacao manual (sem confiar neste site), siga `docs/verificacao-manual.md` no projeto do kit.

<!-- assina:inicio:repo-readme v1 -->
[![assina:v1 · TC-2026-0001](./assinatura-badge.svg)](https://thiagobcdev.gitlab.io/verificar?id=TC-2026-0001)

**Assinado por Thiago Barreto Clemente** · ID `TC-2026-0001` · [Verificar assinatura](https://thiagobcdev.gitlab.io/verificar?id=TC-2026-0001)

<sub>Fingerprint: `SHA256:Zsdbqzg6yTJI38PLMtTRVNEy453RyCHQEhpYooAVoAU=`</sub>
<!-- assina:fim:repo-readme -->
