# Sincronização da Centrífuga com Cloud Firestore

Esta versão da Centrífuga associa os dados do protótipo ao **UID da conta Google autenticada** e sincroniza-os na Cloud Firestore, para que sejam recuperados no computador e no telemóvel.

## Configuração obrigatória antes de utilizar

**A integração de código não cria nem ativa a base de dados automaticamente.** A proprietária do projeto Firebase `centrifuga-517912` tem de efetuar estes passos na consola:

1. Abrir **Firebase Console → Centrífuga → Build → Firestore Database**.
2. Clicar em **Criar base de dados**.
3. Selecionar uma localização adequada aos dados em Portugal, preferencialmente numa região europeia, tendo presente que a localização não deve ser escolhida ao acaso porque poderá não ser alterável. Consultar preços e disponibilidade antes de confirmar.
4. Selecionar **Modo de produção** (acesso negado por omissão), **não** o modo de teste aberto.
5. Depois da criação, abrir o separador **Regras / Rules**.
6. Substituir as regras de acesso iniciais pelo conteúdo completo do ficheiro [`firestore.rules`](../firestore.rules), *desde que esta base de dados seja dedicada à Centrífuga*. Se já existirem outras coleções em uso, integrar o bloco de regras com cuidado para não retirar regras necessárias.
7. Clicar em **Publicar** nas regras.

As regras só permitem ler e escrever o documento `users/{uid}/appData/prototype` ao utilizador autenticado cujo UID seja igual a `{uid}`. Também validam o formato do documento e impedem listagens ou acesso às restantes coleções por esta aplicação.

O ficheiro `firestore.rules` no GitHub é **apenas a cópia de referência**. Publicá-lo no GitHub **não o aplica automaticamente** ao Firebase.

## Como a sincronização funciona

- Primeiro, a pessoa inicia sessão com a sua conta Google.
- A aplicação consulta **o documento no servidor Firestore** correspondente ao UID antes de mostrar os formulários.
- Se existir documento na nuvem, os dados da nuvem são carregados e passam a ser a referência, mesmo quando exista uma cópia local mais antiga.
- Se o documento ainda não existir, a aplicação migra automaticamente o estado local guardado anteriormente para o UID nesse navegador, quando existe, criando o documento na nuvem.
- Os dados são guardados no Firestore após cada alteração, com breve atraso para evitar excesso de escritas.
- Alterações noutro navegador com a mesma conta são recebidas através de um listener Firestore, desde que não haja alterações locais pendentes.
- Há um indicador na aplicação de **Dados sincronizados**, **A guardar na nuvem…** ou erro com botão **Repetir sincronização**.
- A aplicação mantém uma cópia no `localStorage` do navegador. **Não a trata como uma sincronização confirmada** quando o Firestore está indisponível.

## Modelo de dados

Coleção/documento: `users/{uid}/appData/prototype`.

Campos:

- `schema`: número `1`;
- `stateJson`: string JSON com o estado do protótipo (até 250 000 caracteres/bytes, sujeito aos limites Firestore);
- `updatedAt`: timestamp do servidor.

O conteúdo corresponde aos valores e listas já suportados pelo protótipo. **Os valores demonstrativos do Resumo continuam demonstrativos**; não foram implementadas integrações reais de leitura de consumos ou preços.

## Limites e precauções

- As escritas são *last-write-wins*: **duas pessoas/dispositivos a editar simultaneamente a mesma conta podem sobrescrever alterações**. O indicador de estado avisa quando há alterações por sincronizar, mas não há resolução automática de conflitos.
- Durante falhas de ligação, **a aplicação bloqueia o carregamento inicial dos formulários** em vez de mostrar dados locais potencialmente desatualizados como se estivessem sincronizados.
- Se falhar uma escrita, os dados permanecem em cache local e o utilizador pode tentar novamente; deve confirmar o estado «Dados sincronizados» antes de mudar de dispositivo.
- Não se destina ainda ao armazenamento de dados financeiros sensíveis ou dados de faturação de terceiros sem revisão de privacidade, consentimentos e segurança.
- Se a base de dados for criada com regras diferentes, aparecerá um erro de permissões e os dados **não serão sincronizados**.
- O serviço Firestore tem quotas e preços; consultar o plano e a utilização na consola Firebase.

## Teste de aceitação

1. Entrar em `https://centr-fuga.vercel.app/` no computador com a conta Google.
2. Registar um valor de teste em Máquina ou Perfil e confirmar **Dados sincronizados**.
3. Abrir a mesma aplicação no telemóvel e entrar **com a mesma conta Google**.
4. Confirmar que o valor aparece no telemóvel.
5. Alterá-lo no telemóvel e confirmar que aparece no computador, ou atualizar a página.
6. Sair e entrar com outra conta Google: os dados da primeira conta não devem aparecer.
7. Validar as regras de segurança com o Firebase Rules Playground ou Emulator Suite, confirmando que uma conta não lê nem escreve `users/{uid}` de outra.

### Estado da validação

A sintaxe do JavaScript foi verificada. **Não foi possível testar um login Google real nem ler/escrever no projeto Firestore da proprietária neste ambiente sem acesso autenticado ao Firebase.** A sincronização de produção só deve ser considerada concluída após criar a base de dados, publicar as regras e passar os testes de aceitação.
