# Relatório de Vendas: Xbox Game Pass Subscriptions 🎮

Este documento detalha o processo de construção do dashboard de vendas de assinaturas, focando em métricas de receita para EA Play, Minecraft e Xbox Game Pass.

---

## 1. Estrutura de Dados (ETL)
Para este painel, os dados foram tratados e modelados da seguinte forma:
* **Fontes de dados:** Tabelas de transações de vendas de assinaturas.
* **Transformação:** Limpeza de valores nulos e formatação de datas.
* **Colunas Principais:** * `Tipo de Assinatura` (Annual, Monthly, Quarterly)
    * `Serviço` (EA Play, Minecraft, Xbox Game Pass)
    * `Valor (R$)`
    * `Status de Renovação` (Yes/No)

---

## 2. Design e Identidade Visual
O dashboard utiliza a identidade visual da marca **Xbox**, priorizando a acessibilidade e o contraste:
* **Paleta de Cores:** Verde Xbox (#107C10), Cinza Claro para o fundo e Branco para os cards.
* **Menu Lateral:** Barra de navegação à esquerda com foto de perfil do usuário (`Maria`) e segmentadores de dados.
* **Cabeçalho:** Logotipo oficial e título centralizado com linha de separação.

---

## 3. Componentes do Dashboard

### A. Filtros (Slicers)
Localizados no menu lateral esquerdo, permitem filtrar todo o painel por:
* **Periodicidade:** Opções de *Annual*, *Monthly* e *Quarterly*.

### B. Cartões de Métricas (KPIs)
Cards superiores que mostram o faturamento Total, Mensal e Quadrimestral acumulado no período de 2024:
* **Total EA Play Season Pass:** Exibindo o valor **.
* **Total Minecraft Season Pass:** Exibindo o valor **.
* *Destaque:* Uso de ícones (logos) para facilitar a leitura rápida.

### C. Gráfico de Barras Horizontais
Gráfico principal na parte inferior mostrando a distribuição das assinaturas do **Xbox Game Pass**:
* **Eixo Y:** Status (Yes/No - indicando se a assinatura está ativa ou renovada).
* **Eixo X:** Volume financeiro em Reais.

---

## 4. Cálculos Utilizados (DAX/Fórmulas)
Exemplos de medidas que poderiam ser aplicadas:

```dax
// Medida filtrada para EA Play
=INFODADOSTABELADINÂMICA("EA Play Season Pass

// Medida filtrada para Minecraft:
=INFODADOSTABELADINÂMICA("Minecraft Season Pass Price";$B$32)
