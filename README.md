# Sistema de Banco de Dados - Locadora de Veículos

Projeto de banco de dados relacional desenvolvido para a disciplina de **Fundamentos de Banco de Dados (UNINTER)**. O projeto abrange desde a modelagem conceitual (MER) até a implementação de consultas complexas em SQL.

## Tecnologias Utilizadas
* **MySQL:** Banco de Dados Relacional.
* **MySQL Workbench:** Ferramenta de modelagem e execução de scripts.

## Estrutura do Projeto
O banco de dados conta com tabelas para gerenciar:
- **Clientes:** Cadastro completo com CPF e endereços.
- **Veículos:** Controle de frota, incluindo ano, placa e valor de diária.
- **Locações:** Vínculo entre clientes e veículos com controle de datas.
- **Financeiro:** Registro de pagamentos e status (Pago/Pendente).
- **Manutenção:** Histórico de custos e reparos nos veículos.

## Consultas Implementadas (Queries)
1. Listagem de manutenções com custos.
2. Cálculo de faturamento total (SUM).
3. Ranking de veículos mais alugados (LEFT JOIN + COUNT).
4. Relatório de inadimplência (INNER JOIN + WHERE).

---
**Vitor Sales Davanzo**