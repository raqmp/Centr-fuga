# Firebase Authentication — acesso com Google

## Implementação

O `index.html` integra **Firebase Authentication** na aplicação Web estática, sem backend, usando módulos do SDK Firebase obtidos através da CDN oficial da Google. É apresentado um painel de autenticação discreto entre o cabeçalho original e a navegação.

- **Continuar com Google**: abre uma janela de início de sessão através de `signInWithPopup()`.
- **Sessão iniciada**: mostra o nome ou e-mail da conta Google, conforme disponibilizado pelo Firebase.
- **Terminar sessão**: executa `signOut()`.
- `onAuthStateChanged()` acompanha a sessão e atualiza o painel.
- Os erros comuns de autenticação são apresentados em português europeu.
- O painel fica indisponível e mostra aviso se os módulos externos não puderem ser carregados.
- A interface, a navegação e os cálculos originais mantêm-se. **Não existe ligação dos históricos de lavagens, orçamento ou máquina a uma conta** nesta versão.

## Configuração Firebase

- Projeto Firebase: `centrifuga-517912`
- Domínio de autenticação: `centrifuga-517912.firebaseapp.com`
- Domínio Vercel indicado pela proprietária: `centr-fuga.vercel.app`
- GitHub Pages: `raqmp.github.io`

No Firebase Console, confirmar que **Authentication → Método de login → Google** está ativado e que **Authentication → Configurações → Domínios autorizados** inclui as origens em que a app é publicada (apenas o hostname, sem `https://`).

Em especial, confirmar a origem `https://centr-fuga.vercel.app` nas **Origens JavaScript autorizadas** do cliente OAuth que esteja efetivamente associado ao fornecedor Google deste projeto Firebase, se necessário. O Firebase pode criar/usar o seu próprio cliente OAuth; os clientes de diferentes projetos não são intercambiáveis.

## Segurança e limitações

A configuração pública Web do Firebase (`apiKey`, `authDomain`, `projectId`, `appId`) **não contém o Client Secret** OAuth. Não adicionar segredos ou credenciais de serviço ao HTML. Restringir a API key às APIs necessárias no Google Cloud, quando aplicável, e proteger quaisquer dados futuros com regras de acesso específicas por `uid` no Firestore.

**Não foi configurada qualquer base de dados**; autenticação não implica gravação de lavagens nem separação de dados entre contas. Antes de guardar dados pessoais, definir regras de segurança e uma política de privacidade.

## Testes

- Validada a sintaxe do JavaScript original e do novo módulo com `node --check`.
- Verificada a integridade estrutural do HTML e do código original.
- **Pendente:** testar um início e fim de sessão Google reais em `https://centr-fuga.vercel.app` e, se necessário, em GitHub Pages, e testar o fluxo num browser com acesso externo à CDN do Firebase.

Se o popup for bloqueado, autorizar janelas emergentes. Se aparecer `auth/unauthorized-domain`, rever os domínios autorizados do projeto Firebase utilizado.
