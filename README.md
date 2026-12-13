# QA Testing Portfolio

Portfólio de testes manuais - Começando em QA

## Projeto 1 - Teste de Login - SauceDemo

Site testado: saucedemo.com
Ferramenta: Manual, Chrome no Windows

### Casos de teste executados

1. Login válido - standard_user / secret_sauce - PASSOU
2. Senha incorreta - standard_user / senha_errada - PASSOU - Mostrou mensagem de erro
3. Username vazio - PASSOU - Mostrou "Username is required"
4. Password vazio - PASSOU - Mostrou "Password is required"
5. Usuário bloqueado - locked_out_user - PASSOU - Mostrou "Sorry, this user has been locked out"

### Bug encontrado

**Título:** Imagens dos produtos trocadas com problem_user

**Passos:**
1. Acessar saucedemo.com
2. Username: problem_user
3. Password: secret_sauce
4. Clicar em LOGIN

**Esperado:** Cada produto mostrar sua foto correta
**Aconteceu:** Sauce Labs Backpack mostrou foto errada, Bike Light também
**Evidência:**
<img width="712" height="326" alt="image" src="https://github.com/user-attachments/assets/dae026d9-8fb8-481e-8010-483bc2926feb" />
<img width="1111" height="506" alt="image" src="https://github.com/user-attachments/assets/26e84b8e-1bd4-40ad-86c0-75732f297525" />


**Severidade:** Média
