# 📊 Análise de Consumo de Materiais e Acurácia de Previsão

## 🌐 Visão Geral
Este projeto analisa dados de consumo de materiais com o objetivo de avaliar a acurácia das previsões e identificar riscos de ruptura e excesso de estoque.

Os dados foram carregados no Google BigQuery, onde foi criada uma view analítica enriquecida para cálculo de métricas de erro e suporte a análises em diferentes dimensões (material, categoria e tempo).

⚠️ Observação: Este projeto foi desenvolvido com base em um cenário de negócio fictício para fins analíticos.

---

## 🛠️ Tecnologias
- ☁️ Google BigQuery (armazenamento e transformação)
- 🧠 SQL (modelagem e análise de dados)
- 📊 Looker Studio (visualização e dashboard)

---

## 📊 Dashboard
[![Visualização do Dashboard](material_consumption_forecast_logo.png)](https://datastudio.google.com/s/vqtY1ljDX7Y)

🔗 Clique na imagem acima ou acesse diretamente:  
https://datastudio.google.com/s/vqtY1ljDX7Y

---

## 📥 Fonte de Dados
- Fonte: dataset em CSV carregado manualmente no BigQuery  
- Tabela bruta: `material_consumo_raw`

---

## 🔄 Modelagem de Dados

Foi criada uma view analítica enriquecida no BigQuery para suportar análises downstream:

`material_consumo_enriched`

### Principais transformações:
- Extração de **ano e mês**
- Cálculo de:
  - Erro absoluto
  - Erro percentual
- Classificação do desvio:
  - Desvio pequeno
  - Desvio médio
  - Desvio grande
- Agregações com funções de janela:
  - Consumo total por material (mensal)
  - Consumo total por família
  - Consumo total por categoria

---

## 🧠 Lógica SQL

```sql
-- Erro absoluto entre previsto e realizado
ABS(qtd_realizada - qtd_prevista) AS erro_absoluto,

-- Erro percentual
SAFE_DIVIDE(qtd_realizada - qtd_prevista, qtd_prevista) AS erro_percentual
```

## 📈 Principais Insights

- A acurácia da previsão impacta diretamente os resultados do negócio, com desvios significativos observados  
- Riscos de ruptura e excesso de estoque são diretamente influenciados pelos erros de previsão  
- Materiais do tipo Smooth apresentam maior erro médio, enquanto os do tipo Erratic são mais voláteis  
- 10 materiais concentram uma parcela relevante do impacto financeiro (~R$235M ao ano)  
- Foi identificado viés de previsão: o realizado supera o previsto em 11 de 12 meses  
- Forte efeito de sazonalidade, especialmente em meses de pico como junho e julho  

---

## 📊 Abordagem Analítica

- Análise temporal (mensal)  
- Análise segmentada por:  
  - Material  
  - Família de material  
  - Categoria de demanda (Smooth vs Erratic)  
- KPI principal:  
  - MAPE (Erro Percentual Absoluto Médio)  

---

## 💡 Impacto no Negócio

Erros de previsão podem gerar:

- Ruptura de estoque → perda de vendas  
- Excesso de estoque → capital imobilizado  
- Replanejamento → ineficiência operacional  

---

## 🚀 Recomendações

- Aplicar estratégias de previsão diferenciadas para demandas Smooth e Erratic  
- Investigar a causa raiz dos materiais com maior impacto  
- Implementar ajustes de sazonalidade nos modelos de previsão  

---

## 📄 Apresentação

Este projeto inclui uma análise com foco em negócio e recomendações estratégicas:

📥 Ver apresentação: [Analytics Engineer Case](./apresentacao_pt.pdf)

---

## 🔮 Próximos Passos

- Melhorar os modelos de previsão  
- Automatizar o monitoramento via dashboards  
- Implementar alertas para cenários de alto desvio  
