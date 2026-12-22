# QA Testing Portfolio

Portfólio de Quality Assurance (QA) com foco em testes manuais, testes de API, identificação de defeitos, documentação de cenários de teste (incluindo BDD/Gherkin) e evidências.

## 🗂️ Índice de Projetos

* **Projeto 1:** Testes Funcionais Web & BDD — SauceDemo *(abaixo)*
* **Projeto 2:** [Testes de API REST & Bug Report — Restful-Booker (Postman)](./restful-booker-api)
* **Projeto 3:** [Testes de API REST & Autenticação JWT — ServeRest (Postman)](./serverest-api)

---

## Projeto 1 — Testes Funcionais de Login | SauceDemo

**Aplicação testada:** https://www.saucedemo.com/

**Tipo de teste:** Testes funcionais manuais e especificação em BDD (Gherkin)

**Ambiente:**
- Sistema operacional: Windows
- Navegador: Google Chrome
- Ferramenta: Testes manuais

### 1. Casos de teste executados

| ID | Cenário | Resultado | Status |
|---|---|---|---|
| CT-001 | Login com credenciais válidas | Acesso realizado com sucesso | PASSOU |
| CT-002 | Login com senha incorreta | Mensagem de erro exibida | PASSOU |
| CT-003 | Login com username vazio | Mensagem "Username is required" | PASSOU |
| CT-004 | Login com password vazio | Mensagem "Password is required" | PASSOU |
| CT-005 | Login com usuário bloqueado | Mensagem de usuário bloqueado exibida | PASSOU |

### 2. Cenários de teste em BDD (Gherkin)

Critérios de aceite da funcionalidade de autenticação estruturados na sintaxe **Gherkin** (`Dado / Quando / Então`):

```gherkin
Funcionalidade: Autenticação de usuário no SauceDemo

  Cenário: Login com sucesso utilizando credenciais válidas
    Dado que o usuário está na página de login do SauceDemo
    Quando ele informa o usuário "standard_user"
    E informa a senha "secret_sauce"
    E clica no botão "LOGIN"
    Então o sistema deve redirecionar para o catálogo de produtos

  Cenário: Tentativa de login com usuário bloqueado
    Dado que o usuário está na página de login do SauceDemo
    Quando ele informa o usuário "locked_out_user"
    E informa a senha "secret_sauce"
    E clica no botão "LOGIN"
    Então o sistema deve exibir a mensagem de erro "Epic sadface: Sorry, this user has been locked out."
```

### 3. Defeito identificado

**ID:** BUG-001

**Título:** Imagens de produtos exibidas incorretamente para o usuário problem_user.

**Usuário utilizado:** problem_user

**Pré-condição:** Acessar a aplicação com o usuário de teste informado.

**Passos para reproduzir:**
1. Acessar https://www.saucedemo.com/.
2. Informar o usuário `problem_user`.
3. Informar a senha `secret_sauce`.
4. Clicar em LOGIN.
5. Verificar as imagens dos produtos na página inicial.

**Resultado esperado:**

Cada produto deve apresentar a imagem correspondente ao seu nome e descrição.

**Resultado obtido:**

Foram identificadas imagens incorretas em produtos como Sauce Labs Backpack e Sauce Labs Bike Light.

**Severidade:** Média.

**Status:** Defeito identificado e reproduzido.

### 4. Evidências do defeito

**Evidência 01 — Sauce Labs Backpack**

![Evidência do produto Sauce Labs Backpack](https://github.com/user-attachments/assets/dae026d9-8fb8-481e-8010-483bc2926feb)

**Evidência 02 — Sauce Labs Bike Light**

![Evidência do produto Sauce Labs Bike Light](https://github.com/user-attachments/assets/26e84b8e-1bd4-40ad-86c0-75732f297525)

---

## Conhecimentos praticados

- Testes funcionais manuais
- Especificação de cenários em BDD (Gherkin)
- Testes positivos e negativos
- Validação de campos obrigatórios
- Testes de autenticação
- Identificação e documentação de defeitos (Bug Reporting)
- Registro de evidências
- Análise de resultados esperados e obtidos
