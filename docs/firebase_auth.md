# Firebase Authentication — acesso com Google

## Implementação

O `index.html` integra **Firebase Authentication** na aplicação Web estática, sem backend, usando módulos do SDK Firebase obtidos através da CDN oficial da Google. **A página de login é independente e obrigatória:** a aplicação e as cinco secções só são apresentadas quando o Firebase confirma uma conta autenticada.

- **Continuar com Google**: botão na página separada de login que abre uma janela de início de sessão através de `signInWithPopup()`.
- **Sessão iniciada**: apresenta a aplicação e mostra o nome ou e-mail da conta Google num pequeno cabeçalho de conta.
- **Terminar sessão**: executa `signOut()` e regressa à página de login.
- `onAuthStateChanged()` acompanha a sessão e atualiza o painel.
- Os erros comuns de autenticação são apresentados em português europeu.
- O painel fica indisponível e mostra aviso se os módulos externos não puderem ser carregados.
- A interface, a navegação e os cálculos originais mantêm-se. Nesta versão, os dados introduzidos ficam guardados em `localStorage` **por UID Google e apenas neste navegador**; não estão sincronizados ou protegidos por uma base de dados.

## Configuração Firebase

- Projeto Firebase: `centrifuga-517912`
- Domínio de autenticação: `centrifuga-517912.firebaseapp.com`
- Domínio Vercel indicado pela proprietária: `centr-fuga.vercel.app`
- GitHub Pages: `raqmp.github.io`

No Firebase Console, confirmar que **Authentication → Método de login → Google** está ativado e que **Authentication → Configurações → Domínios autorizados** inclui as origens em que a app é publicada (apenas o hostname, sem `https://`).

Em especial, confirmar a origem `https://centr-fuga.vercel.app` nas **Origens JavaScript autorizadas** do cliente OAuth que esteja efetivamente associado ao fornecedor Google deste projeto Firebase, se necessário. O Firebase pode criar/usar o seu próprio cliente OAuth; os clientes de diferentes projetos não são intercambiáveis.

## Segurança e limitações

A configuração pública Web do Firebase (`apiKey`, `authDomain`, `projectId`, `appId`) **não contém o Client Secret** OAuth. Não adicionar segredos ou credenciais de serviço ao HTML. Restringir a API key às APIs necessárias no Google Cloud, quando aplicável, e proteger quaisquer dados futuros com regras de acesso específicas por `uid` no Firestore.

**Não foi configurada qualquer base de dados**. O isolamento por conta é local ao navegador, usando `localStorage` com uma chave indexada pelo `uid`. Este mecanismo não protege os dados contra outras pessoas com acesso ao mesmo perfil de navegador, nem permite recuperar dados noutro dispositivo. Não introduzir informações sensíveis nesta demonstração. Para dados privados reais é necessário configurar Cloud Firestore com regras que autorizem cada utilizador apenas nos seus próprios documentos (`request.auth.uid`), bem como uma política de privacidade.

## Testes

- Validada a sintaxe do JavaScript original e do novo módulo com `node --check`.
- Verificada a integridade estrutural do HTML e do código original.
- Testado em Chromium o ecrã separado de login, acesso condicionado, a saída e a alternância entre contas de teste com armazenamento simulado.
- **Pendente:** testar um início e fim de sessão Google reais em `https://centr-fuga.vercel.app` e, se necessário, em GitHub Pages, e testar o fluxo num browser com acesso externo à CDN do Firebase.

Se o popup for bloqueado, autorizar janelas emergentes. Se aparecer `auth/unauthorized-domain`, rever os domínios autorizados do projeto Firebase utilizado.
