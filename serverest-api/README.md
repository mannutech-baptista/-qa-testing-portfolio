# 🛒 Testes de API REST — ServeRest (Postman)

Projeto prático de validação de API de e-commerce utilizando o **ServeRest**, com foco em fluxos autenticados (Bearer Token), segurança, regras de negócio e cenários negativos.

* **API Testada:** [ServeRest](https://serverest.dev/)
* **Ferramentas:** Postman, JSON, Bearer Token (JWT), HTTP Status Codes

---

## 📋 Cenários de Teste Executados

| ID | Cenário de Teste | Método & Endpoint | Tipo | Status Esperado | Status Obtido | Resultado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-01** | Cadastrar usuário administrador com dados válidos | `POST /usuarios` | Positivo | `201 Created` | `201 Created` | ✅ Passou |
| **CT-02** | Tentar cadastrar usuário com e-mail já existente | `POST /usuarios` | Negativo | `400 Bad Request` | `400 Bad Request` | ✅ Passou |
| **CT-03** | Realizar login e gerar Bearer Token de acesso | `POST /login` | Positivo | `200 OK` | `200 OK` | ✅ Passou |
| **CT-04** | Tentar cadastrar produto sem enviar token de autenticação | `POST /produtos` | Negativo / Segurança | `401 Unauthorized` | `401 Unauthorized` | ✅ Passou |
| **CT-05** | Cadastrar novo produto autenticado com Bearer Token | `POST /produtos` | Positivo | `201 Created` | `201 Created` | ✅ Passou |
| **CT-06** | Listar catálogo de produtos confirmando persistência | `GET /produtos` | Positivo | `200 OK` | `200 OK` | ✅ Passou |

---

## 📸 Evidência de Execução Autenticada
![Evidência Produto Autenticado](./evidencia-produto-autenticado.png)

---

## 📂 Arquivos do Projeto
* `ServeRest API Tests - E-commerce.postman_collection.json` — Coleção exportada do Postman pronta para importação e execução.
* `evidencia-produto-autenticado.png` — Captura de tela comprovando o cadastro autenticado (`CT-05`).
