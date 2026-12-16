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

## 16-12-2026 — Integração Google Login (Firebase)

- Adicionado painel de autenticação discreto após o cabeçalho original.
- Introduzidos botões «Continuar com Google» e «Terminar sessão» através de Firebase Authentication e `signInWithPopup`.
- Exibição do nome/e-mail da conta autenticada e mensagens de erro em português europeu.
- Preservados o código do protótipo consolidado, as cinco secções e os cálculos originais.
- Documentação em `docs/firebase_auth.md` sobre configuração, funcionamento, limitações e testes ainda necessários.
- **Nota:** autenticação não guarda automaticamente dados de lavagens nem cria uma base de dados. O fluxo real de login no domínio Vercel fica por testar.

## 16-12-2026 — Ecrã de login independente e acesso por utilizador

- Criada página inicial exclusiva de início de sessão com Google, antes das cinco secções da aplicação.
- A aplicação só fica visível depois de o Firebase confirmar a autenticação; terminar sessão regressa ao login.
- Adicionado armazenamento demonstrativo dos dados introduzidos em `localStorage`, separado pelo UID Firebase, no mesmo navegador, sem sincronização ou segurança de base de dados.
- Mantidos a navegação, os cálculos e os cinco separadores originais.
- Testado em Chromium com conta simulada e alternância de dados locais entre dois UIDs; início de sessão Google real ainda por verificar no domínio de produção.

## 16-12-2026 — Cloud Firestore: sincronização entre dispositivos (preparada)

- Adicionada integração Cloud Firestore ao login Google já existente.
- O estado do protótipo passa a ser lido do documento `users/{uid}/appData/prototype` antes de abrir as cinco secções.
- Guardadas alterações na nuvem e recebidas atualizações por `onSnapshot` entre dispositivos com a mesma conta.
- Migração dos dados locais anteriormente guardados quando ainda não existe documento na nuvem.
- Controlo de erros, indicador de sincronização e opção de repetir operações falhadas.
- Introduzido o ficheiro `firestore.rules` com acesso exclusivo ao documento do utilizador autenticado.
- Criado guia `docs/firestore_sync.md` com ativação da base de dados, publicação das regras e testes de aceitação.
- **A integração deve ficar em fase de preparação até existir Firestore criado e regras publicadas no projeto Firebase.** Não foi executado teste real contra a base de dados da proprietária.
