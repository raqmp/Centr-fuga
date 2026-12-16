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

## Publicação no GitHub Pages

Foi acrescentado um workflow em `.github/workflows/pages.yml` que publica **apenas** `index.html`, sem expor o diretório `docs/` no site.

Para a publicação funcionar, em **Settings → Pages → Build and deployment**, seleciona **GitHub Actions**. O endereço previsto, **após uma execução de publicação bem-sucedida**, é: https://raqmp.github.io/Centr-fuga/.

**Estado verificado em 16-12-2026:** a publicação ainda não está ativa. A execução automática falhou porque o Pages ainda não está configurado e o GitHub recusou a tentativa de ativação através do token do workflow (`Resource not accessible by integration`). É necessário selecionar **GitHub Actions** nas definições do Pages e executar novamente o workflow. Consultar [a tarefa de publicação](https://github.com/raqmp/Centr-fuga/issues/3).

## Materiais originais ainda por incorporar

O projeto tem um arquivo de referência com **64 PNG** (`Centrifuga_imagens_PNG.zip`) e o ficheiro Word original (`Briefing Centrífuga Raquel Pascoal.docx`). A interface do GitHub utilizada para a importação não disponibilizou envio direto dos ficheiros binários a partir desta sessão: por isso, **não estão nesta versão do repositório**. As imagens não são dependências do `index.html`. O texto do briefing está disponível em `docs/briefing.md`, mas não preserva integralmente a formatação/imagens do Word.

## Desenvolvimento e fontes

Projeto focado em Portugal e escrito em português europeu. Dados técnicos, tarifários, preços e percursos futuros deverão ser fundamentados em fontes portuguesas verificáveis; o projeto não deve inventar marcas, consumos, estabelecimentos ou preçários.

**Estado:** protótipo demonstrativo. Foi realizada uma verificação de sintaxe JavaScript e um teste automatizado de abertura e navegação pelas cinco secções em Chromium sem erros JavaScript observados; testes exaustivos de formulários, acessibilidade, dispositivos e usabilidade continuam pendentes.

> A versão aqui publicada preserva o HTML consolidado. A inclusão no repositório, por si só, não transforma as funcionalidades demonstrativas em integrações reais.
