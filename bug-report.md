## BUG-01: Tela branca ao tentar login com senha inválida
- **Caso de Teste relacionado:** CT-02 (Login com senha inválida)
- **Severidade:** Alta
- **Prioridade:** Alta
- **Ambiente:** Navegador Google Chrome (Desktop) / Ambiente de Testes
- **Status:** Aberto

### Descrição
Ao informar um e-mail válido e uma senha incorreta na tela de login e clicar em "Entrar", o sistema não exibe a mensagem de erro esperada e trava exibindo uma tela totalmente branca.

### Passos para reproduzir
1. Acessar a tela de login.
2. Preencher o campo "E-mail" com `usuario.qa@exemplo.com`.
3. Preencher o campo "Senha" com `SenhaErrada@999`.
4. Clicar no botão "Entrar".

### Resultado atual
O sistema trava e exibe uma tela em branco, impedindo o usuário de tentar novamente sem recarregar a página.

### Resultado esperado
O sistema deve manter o usuário na tela de login e exibir uma mensagem clara informando que o e-mail ou a senha são inválidos.

### Evidência
*(Em um projeto real, aqui você anexaria o link de um print ou vídeo mostrando a tela branca.)*