# ☕ Cafeteria BomGosto — Sistema de Controle de Vendas em SQL

📚 Projeto desenvolvido como parte do **curso de Formação Full Stack - Mais Pra Ti**.  
O objetivo é criar e manipular um banco de dados relacional para o controle das vendas de uma cafeteria fictícia chamada **BomGosto**.

---

## 🧠 Contexto do Problema

A **Cafeteria BomGosto** controla suas vendas através de **comandas**.  
Cada comanda possui um **código único**, **data**, **número da mesa** e o **nome do cliente**.  
Nos **itens da comanda**, são relacionados os cafés vendidos, que estão cadastrados em um **cardápio**.

Regras do sistema:
- Cada item da comanda possui o **código do café** (do cardápio) e a **quantidade** vendida.  
- **Não é permitido repetir o mesmo café** na mesma comanda.  
- O **cardápio** contém o **nome único do café**, **descrição da composição** e **preço unitário**.

---

## 🗂️ Estrutura do Banco de Dados

### Tabela: `cardapio`
| Coluna        | Tipo         | Descrição                |
|----------------|--------------|--------------------------|
| id_cardapio    | INT (PK)     | Código do café           |
| nome           | VARCHAR(50)  | Nome do café             |
| descricao      | TEXT         | Descrição do café        |
| preco_unitario | DECIMAL(10,2)| Preço unitário           |

### Tabela: `comanda`
| Coluna      | Tipo         | Descrição                |
|--------------|--------------|--------------------------|
| id_comanda   | INT (PK)     | Código da comanda        |
| data         | DATE         | Data da venda            |
| mesa         | INT          | Número da mesa           |
| cliente      | VARCHAR(100) | Nome do cliente          |

### Tabela: `item_comanda`
| Coluna      | Tipo         | Descrição                      |
|--------------|--------------|--------------------------------|
| id_comanda   | INT (FK)     | Referência à comanda           |
| id_cardapio  | INT (FK)     | Referência ao café do cardápio |
| quantidade   | INT          | Quantidade vendida             |

---

## 🧾 Consultas SQL

### 1️⃣ Listar o cardápio ordenado por nome:
```
SELECT * FROM cardapio
ORDER BY nome;
2️⃣ Listar todas as comandas com seus itens e cafés:
```
```
SELECT 
    c.id_comanda,
    c.data,
    c.mesa,
    c.cliente,
    ca.nome AS nome_cafe,
    ca.descricao,
    i.quantidade,
    ca.preco_unitario,
    (i.quantidade * ca.preco_unitario) AS preco_total
FROM comanda c
JOIN item_comanda i ON c.id_comanda = i.id_comanda
JOIN cardapio ca ON i.id_cardapio = ca.id_cardapio
ORDER BY c.data, c.id_comanda, ca.nome;
3️⃣ Exibir todas as comandas com o valor total:
sql
Copiar código
SELECT 
    c.id_comanda,
    c.data,
    c.mesa,
    c.cliente,
    SUM(i.quantidade * ca.preco_unitario) AS valor_total
FROM comanda c
JOIN item_comanda i ON c.id_comanda = i.id_comanda
JOIN cardapio ca ON i.id_cardapio = ca.id_cardapio
GROUP BY c.id_comanda, c.data, c.mesa, c.cliente
ORDER BY c.data;
4️⃣ Exibir apenas as comandas com mais de um tipo de café:
sql
Copiar código
SELECT 
    c.id_comanda,
    c.data,
    c.mesa,
    c.cliente,
    SUM(i.quantidade * ca.preco_unitario) AS valor_total
FROM comanda c
JOIN item_comanda i ON c.id_comanda = i.id_comanda
JOIN cardapio ca ON i.id_cardapio = ca.id_cardapio
GROUP BY c.id_comanda, c.data, c.mesa, c.cliente
HAVING COUNT(i.id_cardapio) > 1
ORDER BY c.data;
5️⃣ Total de faturamento por data:
```
```
SELECT 
    c.data,
    SUM(i.quantidade * ca.preco_unitario) AS faturamento_total
FROM comanda c
JOIN item_comanda i ON c.id_comanda = i.id_comanda
JOIN cardapio ca ON i.id_cardapio = ca.id_cardapio
GROUP BY c.data
ORDER BY c.data;
```
💻 Tecnologias Utilizadas
SQL (PostgreSQL)

Modelagem Relacional

Consultas SQL com JOIN, GROUP BY, HAVING e ORDER BY

👩‍💻 Autoria
Projeto desenvolvido por Rachel Dantas (@rs2chel)
💡 Estudante de Análise e Desenvolvimento de Sistemas
📘 Curso de Formação Full Stack — Mais Pra Ti
