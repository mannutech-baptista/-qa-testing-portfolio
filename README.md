# QA Testing Portfolio

Portfólio de Quality Assurance (QA) com foco em testes manuais, identificação de defeitos, documentação de cenários de teste e evidências.

## Sobre o projeto

Este repositório reúne meus primeiros projetos práticos na área de Quality Assurance, demonstrando minha evolução em testes de software e qualidade.

## Projeto 1 — Testes Funcionais de Login | SauceDemo

**Aplicação testada:** https://www.saucedemo.com/

**Tipo de teste:** Testes funcionais manuais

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

### 2. Defeito identificado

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

### 3. Evidências do defeito

**Evidência 01 — Sauce Labs Backpack**

![Evidência do produto Sauce Labs Backpack](https://github.com/user-attachments/assets/dae026d9-8fb8-481e-8010-483bc2926feb)

**Evidência 02 — Sauce Labs Bike Light**

![Evidência do produto Sauce Labs Bike Light](https://github.com/user-attachments/assets/26e84b8e-1bd4-40ad-86c0-75732f297525)

---

## Conhecimentos praticados

- Testes funcionais manuais
- Testes positivos e negativos
- Validação de campos obrigatórios
- Testes de autenticação
- Identificação e documentação de defeitos (Bug Reporting)
- Registro de evidências
- Análise de resultados esperados e obtidos