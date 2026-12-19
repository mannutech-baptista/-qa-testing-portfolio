# 🧪 Testes de API — Restful-Booker (Postman)

Projeto prático de validação de API REST desenvolvido com **Postman**, aplicando técnicas de testes funcionais, cenários positivos, cenários negativos e análise de regras de negócio.

* **API Testada:** [Restful-Booker](https://restful-booker.herokuapp.com/)
* **Ferramentas:** Postman, JSON, HTTP Status Codes

---

## 📋 Cenários de Teste Executados

| ID | Cenário de Teste | Método & Endpoint | Tipo | Status Esperado | Status Obtido | Resultado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-01** | Gerar token de autenticação com credenciais válidas | `POST /auth` | Positivo | `200 OK` | `200 OK` | ✅ Passou |
| **CT-02** | Criar nova reserva de hotel com dados válidos | `POST /booking` | Positivo | `200 OK` | `200 OK` | ✅ Passou |
| **CT-03** | Consultar reserva recém-criada pelo ID | `GET /booking/{id}` | Positivo | `200 OK` | `200 OK` | ✅ Passou |
| **CT-04** | Buscar reserva com ID inexistente | `GET /booking/999999999` | Negativo | `404 Not Found` | `404 Not Found` | ✅ Passou |
| **CT-05** | Criar reserva com data de check-out anterior ao check-in | `POST /booking` | Negativo / Regra de Negócio | `400 Bad Request` | `200 OK` | ❌ **Falhou (Bug)** |

*(Nota técnica: Como o Restful-Booker é um ambiente público compartilhado que reinicia o banco de dados periodicamente, as consultas de ID criado (`CT-03`) devem ser executadas logo após a criação (`CT-02`)).*

---

## 🐞 Bug Report Documentado

### **[BUG-01] API permite criar reserva com data de check-out anterior à data de check-in**

* **Severidade:** High (Falha na validação de regra de negócio crítica)
* **Endpoint:** `POST https://restful-booker.herokuapp.com/booking`
* **Passos para Reproduzir:**
  1. Enviar uma requisição `POST` para `/booking` com o header `Content-Type: application/json`.
  2. Informar no corpo (`Body`) uma data de `checkin` posterior à data de `checkout` (ex: `"checkin": "2027-05-20"` e `"checkout": "2026-05-10"`).
* **Resultado Esperado:** A API deveria rejeitar a requisição e retornar status **`400 Bad Request`** com mensagem de erro informando que a data de saída não pode ser anterior à de entrada.
* **Resultado Atual:** A API aceita os dados inválidos, grava a reserva no banco de dados e retorna status **`200 OK`** com um `bookingid` válido.

### 📸 Evidência do Bug
![Evidência Bug Data Inválida](./evidencia-bug-data-invalida.png.png)


---

## 📂 Arquivos do Projeto

* `Restful-Booker API Tests.postman_collection.json` — Coleção exportada do Postman pronta para importação e execução.
* `evidencia-bug-data-invalida.png.png` — Captura de tela comprovando a falha de validação de datas no `CT-05`.
