#  Dashboard de Análise de Vendas & Performance Comercial

Este é um projeto de Business Intelligence voltado para o setor de bens de consumo (Fast-Moving Consumer Goods - FMCG), simulando a operação comercial de uma empresa distribuidora de chocolates. O projeto cobre todo o pipeline de dados: desde o tratamento inicial e ETL com **Python**, passando pelo design de interface (UI/UX) no **Figma**, até a modelagem e visualização executiva no **Power BI**.

---

##  Engenharia de Dados & Pipeline de Tratamento (Python)

Antes da ingestão no Power BI, os dados brutos passaram por uma etapa rigorosa de ETL (Extract, Transform, Load) utilizando **Python** e a biblioteca **Pandas**. Essa engenharia prévia garantiu uma base limpa, consistente e otimizada para a modelagem:

* **Remoção de Duplicidades:** Identificação e eliminação de registros duplicados para evitar a inflação artificial dos KPIs.
* **Tratamento de Valores Ausentes (Missing Data):** Limpeza e higienização de campos nulos para mitigar erros em cálculos futuros.
* **Padronização de Tipos:** Conversão de strings de texto para os formatos adequados de data, inteiros e decimais, otimizando a performance do arquivo.

---

## 🎨 Interface e Design (UI/UX)

O layout foi planejado e prototipado no Figma buscando fugir do aspecto nativo e genérico do Power BI, aplicando conceitos modernos de design de interfaces para produtos analíticos:
* **Identidade Visual:** Paleta de cores baseada em tons terrosos, marrom e bege, harmonizando diretamente com o produto (chocolates).
* **Navegação:** Menu lateral esquerdo simulando um ambiente de sistema/SaaS corporativo.
* **Cards Arredondados:** Organização em blocos limpos para reduzir a carga cognitiva do usuário e focar a atenção nos KPIs.

![Visualização do Dashboard](Dashboard_Chocolates.png)

---

## 📊 Principais Indicadores (KPIs) e Visões

* **Investimento em Marketing:** Monitoramento do capital alocado para tração de vendas.
* **Faturamento Total:** Receita bruta acumulada no período analítico.
* **Total de Caixas Vendidas:** Volume total de distribuição física.
* **Evolução Mensal do Faturamento:** Linha temporal indicando a sazonalidade e tendências de receita ao longo dos meses.
* **Faturamento por País:** Ranking geográfico identificando os principais mercados compradores.
* **Faturamento por Canal:** Análise de share de mercado distribuído entre Varejo, Atacado e Online.
* **Top Vendedores:** Ranking horizontal de performance individual da equipe comercial.

---

## 🛠️ Desafios Técnicos Superados & Funcionalidades DAX

Durante o desenvolvimento no Power BI, foram aplicadas boas práticas de tratamento de dados e modelagem avançada:
* **Substituição de Strings e Regionalização:** Ajuste de termos do inglês para o português em canais de distribuição dentro do Power Query.
* **Ordenação Cronológica com DAX:** Criação de colunas calculadas para extrair nomes de meses em português (`pt-BR`) e subsequente ordenação por índices numéricos (`MONTH`), evitando a quebra de sequência lógica em eixos textuais:
  ```dax
  Nome_Mes = FORMAT(Chocolate_Sales_Cleaned[Order_Date], "mmmm", "pt-BR")
  Numero_Mes = MONTH(Chocolate_Sales_Cleaned[Order_Date])
