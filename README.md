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

Abre o `index.html` através de um servidor HTTPS (por exemplo, o GitHub Pages ou a Vercel); o início de sessão Google requer um domínio autorizado e acesso à rede. O protótipo é uma demonstração estática e interativa, sem backend. Os valores do Resumo são **ilustrativos**, não despesas efetivamente apuradas.

Não estão ainda implementadas integrações reais de mapas, identificação por fotografia, leitura de faturas ou códigos de barras, preços atuais de produtos e serviços, nem persistência completa entre sessões. Os campos não verificáveis são apresentados como pendentes de cálculo ou confirmação.

## Entrada obrigatória com Google — versão do protótipo

A aplicação apresenta **uma página inicial exclusiva de início de sessão**, com o botão «Continuar com Google». As cinco secções só são apresentadas **depois de o Firebase confirmar a autenticação**. Dentro da aplicação aparece o nome da conta e a opção «Terminar sessão»; sair volta à página inicial.

A versão original guarda uma cópia local dos dados no navegador. A integração Firestore adiciona armazenamento remoto separado por `uid` Firebase e sincronização, **quando o serviço e as regras forem ativados**.

**Limites importantes:** a cópia `localStorage` não garante privacidade contra pessoas com acesso ao mesmo perfil do navegador. A proteção dos dados remotos depende das regras Firestore aplicadas. As cifras ilustrativas do Resumo continuam demonstrativas.

Validação: sintaxe dos scripts verificada com `node --check`, ecrã de acesso isolado testado num Chromium, entrada de teste simulada e verificação de alternância entre contas em memória/localStorage simulado. **O login Google real deverá ser verificado no domínio Vercel.**

## Sincronização entre computador e telemóvel (Cloud Firestore)

Está preparada a integração de **Cloud Firestore** para associar os dados de cada conta Google ao documento `users/{uid}/appData/prototype`. A aplicação lê os dados ao iniciar sessão, guarda alterações na nuvem e acompanha atualizações noutros dispositivos.

**Configuração obrigatória antes de publicar esta versão:** criar uma base de dados Cloud Firestore no projeto Firebase `centrifuga-517912`, em **modo de produção**, e publicar as regras de acesso restrito contidas em [`firestore.rules`](firestore.rules). Adicionar apenas o ficheiro ao GitHub não instala as regras no Firebase. Sem a base de dados e as regras, a nova versão informa que não consegue carregar os dados e não entra nos formulários, para evitar perdas de informação.

Consulta o [guia de ativação, migração de dados e testes](docs/firestore_sync.md).

**Limitações:** dados concorrentes editados simultaneamente podem resultar em substituições (*last-write-wins*); falhas de rede exigem nova tentativa; a integração não substitui testes reais com as duas sessões e as regras de segurança publicadas.

## Acesso com conta Google (Firebase Authentication)

O protótipo disponibiliza um painel «Continuar com Google», com apresentação da sessão e opção «Terminar sessão». O módulo utiliza o projeto Firebase `centrifuga-517912` configurado pela proprietária.

**O estado do utilizador é gerido pelo Firebase.** Com a base de dados Firestore e as regras ativadas, os valores introduzidos podem ser sincronizados entre dispositivos com a mesma conta. A configuração e os testes de produção ainda precisam de ser concluídos.

Consulta [as instruções e limitações da autenticação](docs/firebase_auth.md).

## Organização

- `index.html` — última versão consolidada do protótipo.
- `docs/Centrifuga_prototipo.md` — cópia documental do HTML integral da mesma versão.
- `docs/Centrifuga_guia_replicacao.md` — guia de replicação.
- `docs/briefing.md` — transcrição textual do briefing fornecido para o projeto.
- `CHANGELOG.md` — registo de versões e alterações.

## Publicação no GitHub Pages

Foi acrescentado um workflow em `.github/workflows/pages.yml` que publica **apenas** `index.html`, sem expor o diretório `docs/` no site.

Para a publicação funcionar, em **Settings → Pages → Build and deployment**, seleciona **GitHub Actions**. O endereço previsto, **após uma execução de publicação bem-sucedida**, é: https://raqmp.github.io/Centr-fuga/.

**Publicação ativada em 16-12-2026**: o [workflow #6](https://github.com/raqmp/Centr-fuga/actions/runs/49793037934) foi concluído com sucesso. Novos commits em `main` acionam uma nova publicação.

## Materiais originais ainda por incorporar

O projeto tem um arquivo de referência com **64 PNG** (`Centrifuga_imagens_PNG.zip`) e o ficheiro Word original (`Briefing Centrífuga Raquel Pascoal.docx`). A interface do GitHub utilizada para a importação não disponibilizou envio direto dos ficheiros binários a partir desta sessão: por isso, **não estão nesta versão do repositório**. As imagens não são dependências do `index.html`. O texto do briefing está disponível em `docs/briefing.md`, mas não preserva integralmente a formatação/imagens do Word.

## Desenvolvimento e fontes

Projeto focado em Portugal e escrito em português europeu. Dados técnicos, tarifários, preços e percursos futuros deverão ser fundamentados em fontes portuguesas verificáveis; o projeto não deve inventar marcas, consumos, estabelecimentos ou preçários.

**Estado:** protótipo demonstrativo. Foi realizada uma verificação de sintaxe JavaScript e um teste automatizado de abertura e navegação pelas cinco secções em Chromium sem erros JavaScript observados; testes exaustivos de formulários, acessibilidade, dispositivos e usabilidade continuam pendentes.

> A versão aqui publicada preserva o HTML consolidado. A inclusão no repositório, por si só, não transforma as funcionalidades demonstrativas em integrações reais.
