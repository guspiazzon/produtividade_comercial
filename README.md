# Produtividade Comercial
Dashboard Comercial de Vendas, Propostas e Metas (SQL Server + Power BI)


Projeto de **Business Intelligence e Engenharia de Dados** de ponta a ponta simulando a operação comercial de uma empresa de crédito e consórcios. A solução abrange desde a modelagem do banco de dados no **SQL Server**, geração automatizada de **2 milhões de registros sintéticos** via *Stored Procedure*, agregação mensal otimizada via *View* até a visualização executiva no **Power BI** com acompanhamento dinâmico de metas por agente, gerente/loja, produto e equipe.

---

## 🎯 Objetivo do Projeto

* Criar uma massa de dados realista e volumosa (2.000.000 de propostas entre **01/01/2024 e 20/12/2026**) respeitando regras de negócio e hierarquia comercial.
* Otimizar a ingestão no Power BI evitando o tráfego de 2 milhões de linhas brutas por meio de uma **camada semântica agregada mensalmente** no SQL Server.
* Entregar um painel gerencial limpo e intuitivo (paleta **Azul e Branco**) com foco em:
  * **Relógio de Meta (Gauge)** dinâmico conforme o filtro selecionado.
  * Desempenho hierárquico da equipe (**UF → Unidade/Loja → Gerente → Agente**).
  * Comparativo de **Realizado vs. Meta por Produto**.
  * Evolução temporal mensal.

---

## 🏢 Regras de Negócio e Escopo

* **Produtos (5):** Empréstimo Pessoal, Empréstimo Consignado, Antecipação de FGTS, Consórcio de Moto e Consórcio de Veículo.
* **Estrutura de Lojas (18 unidades em 6 UFs):**
  * **SP:** São Bento, Interlagos, Grajaú, Taboão da Serra, Itaquera, Santana, Santos
  * **DF:** Brasília 1, Brasília 2
  * **RS:** Porto Alegre 1, Porto Alegre 2
  * **SC:** Joinville
  * **RJ:** Tijuca, Madureira, Bangu, Niterói
  * **MG:** Belo Horizonte, Nova Lima
* **Hierarquia Comercial:** 1 gerente e 3 agentes fixos por unidade (18 gerentes e 54 agentes no total).
* **Base de Clientes:** 300 clientes distintos (`id_cliente` de `10001` a `10300`) com vínculo estável de nome, cidade e UF.
* **Critério de Realizado:** Somente propostas com status **`Aprovada`** ou **`Paga`** compõem o valor realizado.


Segue print do projeto


<img width="1441" height="809" alt="image" src="https://github.com/user-attachments/assets/5a34d706-7fae-4963-a12c-373f03ced210" />

