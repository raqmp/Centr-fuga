# Histórico de versões

## v0.1.0 — Protótipo consolidado (30-11-2026)

- Preservação do protótipo interativo com cinco secções: Resumo, Máquina, Lavagens, Lavandarias e Perfil.
- Consolidação das correções visuais aprovadas, nomeadamente ícones, alinhamentos e botões compactos.
- Correção do símbolo de voltar atrás nas recomendações expandidas de «Onde podes poupar?».
- Disponibilização da versão HTML e da respetiva representação em Markdown.
- Documentação de referência e guia de replicação.
- **Limitações:** funcionalidades externas ainda por implementar; valores ilustrativos identificados; validação visual completa pendente.

## Publicação inicial no GitHub — 16-12-2026

- Importação da versão consolidada para uma nova ramificação de trabalho, sem alterar o histórico da ramificação principal.

## 16-12-2026 — Verificações e preparação da publicação

- Verificado que o HTML consolidado tem SHA-256 `42ea178d8bdce7348f72b4b04fd505610aa216844b58512e9d72af7145e2d211` e 74 396 bytes.
- Executado `node --check` sobre o JavaScript: sem erros de sintaxe.
- Em Chromium local, a interface abriu e foi possível alternar entre as cinco secções sem erros JavaScript observados.
- Acrescentado workflow GitHub Actions para publicar somente `index.html` no GitHub Pages; a ativação em Settings → Pages pode ainda ser necessária.
- Catálogo de 64 PNG e briefing DOCX original continuam pendentes de transferência binária para o repositório.
