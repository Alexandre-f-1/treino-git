# Casos de Teste - Tela de Login

## CT-01: Login com credenciais validas (Caminho Feliz)
- **Objetivo:** Validar que um usuario cadastrado consegue acessar o sistema usando e-mail e senha corretos.
- **Pre-condicao:** O usuario deve possuir uma conta ativa no sistema e estar na tela de login.
- **Dados de teste:**
  - E-mail: `usuario.qa@exemplo.com`
  - Senha: `Senha@123`
- **Passos:**
  1. Acessar a tela de login.
  2. Preencher o campo "E-mail" com o e-mail valido.
  3. Preencher o campo "Senha" com a senha valida.
  4. Clicar no botao "Entrar".
- **Resultado esperado:** O sistema autentica o usuario e redireciona para a tela inicial (Dashboard).

## CT-02: Login com senha invalida
- **Objetivo:** Validar que o sistema impede o acesso e exibe mensagem de erro quando a senha informada esta incorreta.
- **Pre-condicao:** O usuario deve possuir uma conta ativa no sistema e estar na tela de login.
- **Dados de teste:**
  - E-mail: `usuario.qa@exemplo.com`
  - Senha: `SenhaErrada@999`
- **Passos:**
  1. Acessar a tela de login.
  2. Preencher o campo "E-mail" com o e-mail valido.
  3. Preencher o campo "Senha" com uma senha incorreta.
  4. Clicar no botao "Entrar".
- **Resultado esperado:** O sistema nao autentica o usuario, mantem na tela de login e exibe uma mensagem clara informando que e-mail ou senha sao invalidos.

## CT-03: Login com campos obrigatorios vazios
- **Objetivo:** Validar que o sistema impede o envio do formulario e alerta o usuario quando os campos de e-mail e senha estao vazios.
- **Pre-condicao:** O usuario deve estar na tela de login.
- **Dados de teste:**
  - E-mail: `(vazio)`
  - Senha: `(vazio)`
- **Passos:**
  1. Acessar a tela de login.
  2. Deixar os campos "E-mail" e "Senha" em branco.
  3. Clicar no botao "Entrar".
- **Resultado esperado:** O sistema nao permite o login, mantem o usuario na tela atual e exibe uma mensagem de validacao informando que os campos de e-mail e senha sao obrigatorios.