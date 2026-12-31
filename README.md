# 🛒 Sistema de Vendas e Controle de Estoque (ERP Modular)

Sistema de gestão comercial desenvolvido para controle de cadastros, fluxo de vendas e rastreabilidade de estoque. Este projeto compõe a base de um ERP modular focado em arquitetura de dados relacional e desenvolvimento backend.

---

## 🚀 Tecnologias Utilizadas

* **Banco de Dados:** PostgreSQL
* **Backend:** Node.js *(em desenvolvimento)*
* **Ferramentas:** SQL Studio, Visual Studio Code, Git & GitHub

---

## 🗄️ Estrutura do Banco de Dados (`banco.sql`)

A modelagem relacional foi estruturada para garantir a integridade referencial das operações comerciais e o histórico completo de movimentações de mercadorias:

| Tabela | Descrição |
| :--- | :--- |
| **`clientes`** | Armazena os dados cadastrais dos clientes para vinculação aos pedidos de venda. |
| **`produtos`** | Catálogo de mercadorias com preços, descrições e saldo atual disponível em estoque. |
| **`vendas`** | Registra o cabeçalho das transações comerciais (data, cliente vinculado e valor total). |
| **`itens_venda`** | Tabela associativa que detalha os produtos, quantidades e valores unitários de cada venda. |
| **`movimentacoes_estoque`** | Histórico de auditoria que registra todas as entradas, saídas e ajustes de saldo dos produtos. |

---

## ⚙️ Como Executar o Banco de Dados

1. Clone este repositório ou baixe o arquivo `banco.sql`:
   ```bash
   git clone https://github.com
   ```
2. Acesse o seu servidor **PostgreSQL** (via terminal `psql`, pgAdmin ou SQL Studio).
3. Crie um banco de dados para o projeto:
   ```bash
   CREATE DATABASE sistemas_vendas;
   ```
4. Execute o script `banco.sql` dentro do banco recém-criado para gerar todas as tabelas e relacionamentos.

## Protótipo da Interface (PDV)

![Tela do sistema PDV](tela-pdv.png)

---

## 📌 Roadmap do Projeto

- [x] Modelagem relacional e criação das tabelas base (`banco.sql`)
- [ ] Criação de Triggers/Procedures para baixa automática de estoque ao registrar venda
- [ ] Desenvolvimento da API RESTful em **Node.js** (CRUD de clientes, produtos e vendas)
- [ ] Interface web em **React** para operação do PDV e relatórios gerenciais

---

## 👨‍💻 Autor

Desenvolvido por **[Seu Nome]** — Estudante de Análise e Desenvolvimento de Sistemas (ADS).  
[![LinkedIn](https://shields.io)](https://linkedin.com)
