# Centrífuga

**Lava melhor. Gasta com consciência.**

A Centrífuga é um projeto de aplicação dirigido a utilizadores em Portugal que pretende tornar mais claros os custos das lavagens de roupa em casa e em lavandarias e apoiar decisões de poupança.

## Protótipo consolidado · v0.1.0

A versão de referência foi consolidada em **30 de novembro de 2026**.

O [protótipo interativo](index.html) contém cinco secções:

1. **Resumo** — visão mensal das despesas e oportunidades de poupança.
2. **Máquina** — configuração da máquina, programas, temperaturas e tarifários.
3. **Lavagens** — registo de ciclos e introdução dos custos dos produtos.
4. **Lavandarias** — configuração de serviço e previsão de despesas, incluindo deslocações quando os dados estiverem disponíveis.
5. **Perfil** — orçamento, rendimento opcional, preferências e dados de deslocação.

### Como consultar

Abre o ficheiro `index.html` num navegador. O protótipo é uma demonstração estática e interativa, sem backend. Os valores do Resumo são **ilustrativos**, não despesas efetivamente apuradas.

Não estão ainda implementadas integrações reais de mapas, identificação por fotografia, leitura de faturas ou códigos de barras, preços atuais de produtos e serviços, nem persistência completa entre sessões. Os campos não verificáveis são apresentados como pendentes de cálculo ou confirmação.

## Organização

- `index.html` — última versão consolidada do protótipo.
- `docs/Centrifuga_prototipo.md` — cópia documental do HTML integral da mesma versão.
- `docs/Centrifuga_guia_replicacao.md` — guia de replicação.
- `docs/briefing.md` — transcrição textual do briefing fornecido para o projeto.
- `CHANGELOG.md` — registo de versões e alterações.

## Desenvolvimento e fontes

Projeto focado em Portugal e escrito em português europeu. Dados técnicos, tarifários, preços e percursos futuros deverão ser fundamentados em fontes portuguesas verificáveis; o projeto não deve inventar marcas, consumos, estabelecimentos ou preçários.

**Estado:** protótipo demonstrativo. A validação visual completa e os testes de usabilidade permanecem pendentes.

> A versão aqui publicada preserva o HTML consolidado. A inclusão no repositório, por si só, não transforma as funcionalidades demonstrativas em integrações reais.
