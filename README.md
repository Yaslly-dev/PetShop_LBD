# PetShop LBD - Banco de Dados 🐾

Um projeto de modelagem e implementação de banco de dados relacional em MySQL para a gestão de um pet shop com atendimento veterinário. O script SQL cria toda a estrutura do banco, popula as tabelas com dados de exemplo e traz consultas que respondem a perguntas do dia a dia do negócio, aplicando conceitos de chaves primárias, chaves estrangeiras, especialização de entidades e junções entre tabelas.

## 🚀 Funcionalidades e Modelagem

O banco `petshop` é composto por 12 tabelas, organizadas em quatro áreas:

**Funcionários**
- **FUNCIONARIO:** Dados gerais dos colaboradores, como nome completo, CTPS e salário.
- **VETERINARIO:** Especialização de funcionário, identificada pelo CRMV e com a especialidade do profissional (ex: Clínica Geral, Dermatologia, Felinos).
- **AUXILIAR:** Especialização de funcionário para os auxiliares da loja.

**Clientes**
- **CLIENTE:** Nome, CPF e endereço (rua, bairro e cidade).
- **TELEFONE:** Até dois telefones de contato por cliente.

**Animais**
- **ANIMAL:** Nome, raça e o cliente responsável (tutor).
- **CACHORRO:** Especialização de animal com o porte (ex: Grande, Pequeno).
- **GATO:** Especialização de animal com o tipo de pelo (ex: Curto, Longo).

**Atendimento e financeiro**
- **REMEDIO:** Catálogo de medicamentos com a dosagem em miligramas.
- **PRESCRICAO:** Relaciona o funcionário, o veterinário (CRMV), o animal e o remédio prescrito.
- **PAGAMENTO** e **CLIENTE_PAGAMENTO:** Registro dos pagamentos, com data, forma (Pix, cartão de crédito, cartão de débito ou dinheiro) e valor, ligados a cada cliente.

## 🔍 Consultas Incluídas

O final do script traz três consultas de exemplo:
- Listagem do nome e do salário de todos os funcionários.
- Clientes que moram em uma cidade específica (Rio de Janeiro), com bairro e cidade.
- Total gasto por cliente, usando `INNER JOIN`, `SUM`, `GROUP BY` e `ORDER BY`, do maior para o menor valor.

## 🛠️ Tecnologias Utilizadas

- **MySQL**: Sistema gerenciador de banco de dados.
- **SQL (DDL)**: Criação do banco, das tabelas e das chaves estrangeiras (`CREATE TABLE`, `ALTER TABLE`).
- **SQL (DML)**: Inserção, atualização e consulta de dados (`INSERT`, `UPDATE`, `SELECT`).
- **Modelagem relacional**: Relacionamentos 1:N, tabelas de especialização e integridade referencial.

## 📁 Estrutura do Projeto

```
PetShop_LBD/
└── petshop.sql    # Criação do banco, tabelas, dados de exemplo e consultas
```

## ▶️ Como executar

**Pré-requisitos:** MySQL Server instalado (versão 5.7 ou superior) e, opcionalmente, o MySQL Workbench.

**1. Clone este repositório:**
```bash
git clone https://github.com/SEU-USUARIO/PetShop_LBD.git
```

**2. Navegue até a pasta do projeto:**
```bash
cd PetShop_LBD
```

**3. Execute o script no MySQL:**
```bash
mysql -u root -p < petshop.sql
```

Se preferir, abra o `petshop.sql` no MySQL Workbench e execute o script completo (ícone de raio).

**4. Confira o resultado:**
```sql
USE petshop;
SHOW TABLES;
SELECT * FROM CLIENTE;
```

> O script começa com `CREATE DATABASE petshop;`. Se o banco já existir no seu computador, execute `DROP DATABASE petshop;` antes para recriá-lo do zero.
