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

---

## BUG-02: Erro de digitação no botão "Esqueci minha senha"
- **Caso de Teste relacionado:** Validação visual da tela de login
- **Severidade:** Baixa
- **Prioridade:** Alta
- **Ambiente:** Navegador Google Chrome (Desktop) / Ambiente de Testes
- **Status:** Aberto

### Descrição
Na tela de login, o botão de recuperação de senha está funcionando normalmente, mas exibe o texto incorreto *"Esqueci minha semha"* (com **m** no lugar de **n**).

### Passos para reproduzir
1. Acessar a tela de login.
2. Observar o texto exibido no botão/link de recuperação de senha abaixo do campo "Senha".

### Resultado atual
O texto é exibido como *"Esqueci minha semha"*.

### Resultado esperado
O texto deve ser exibido corretamente como *"Esqueci minha senha"*.

### Evidência
*(Em um projeto real, aqui você anexaria um print destacando o erro de ortografia.)*