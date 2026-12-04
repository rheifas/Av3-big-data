# Análise de Negócios com Big Data — Online Retail

**Disciplina:** Análises de Negócios com Uso de Big Data  
**Avaliação:** AV3

## Integrantes

- Danilo Cunha Von Beckerath
- Rafael Mendes Sampaio Scherer
- Uziel Rosival Leite dos Santos

## Problema de negócio e objetivo

Como a análise dos dados de vendas de uma empresa de varejo eletrônico pode contribuir para decisões sobre faturamento, gestão de produtos, mercados consumidores e cancelamentos?

O projeto investiga padrões comerciais por meio da preparação, exploração e análise estatística de transações reais, buscando fundamentar recomendações de negócio e avaliar a eficiência do armazenamento em CSV e Parquet.

## Fonte dos dados

- **Dataset:** Online Retail — UCI Machine Learning Repository, ID 352.
- **Fonte original:** https://archive.ics.uci.edu/dataset/352/online+retail
- **Referência:** Chen, D. (2015). Online Retail. DOI: https://doi.org/10.24432/C5BW33.
- **Licença da base:** CC BY 4.0.
- **Data de acesso registrada na execução:** 03/12/2026.
- **Recorte original:** 01/12/2010 a 09/12/2011.
- **Versão utilizada:** base integral disponibilizada pelo UCI (ID 352), obtida com `ucimlrepo==0.0.7`, por meio de `fetch_ucirepo(id=352).data.original`. O notebook não fixa um identificador de revisão ou hash da fonte remota.
- **Dimensões originais:** 541.909 registros e 8 variáveis (`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`).

Os dados representam operações de uma loja britânica de varejo eletrônico, com clientes de diversos países e valores monetários em libras esterlinas (£). Não é necessário baixar manualmente a base: o notebook realiza a importação pela internet via Google Colab.

## Volume processado e armazenamento

| Etapa | Registros |
|---|---:|
| Base original integral | 541.909 |
| Base limpa, após deduplicação | 536.641 |
| Vendas válidas | 524.878 |
| Linhas de cancelamento após deduplicação | 9.251 |
| Vendas dos meses completos (base dos testes H1–H3) | 500.045 |

A análise H1 utiliza 297 dias com vendas em 12 meses; H2 considera 3.919 códigos de item; H3 utiliza 18.971 pedidos em 15 países com pelo menos 20 pedidos; H4 utiliza 24.885 documentos da base limpa nos meses completos. Dezembro de 2011 foi excluído das comparações mensais por ser parcial, mas incluído nos totais financeiros do período integral.

| Arquivo gerado | Tamanho aproximado (MiB) |
|---|---:|
| dados/online_retail.csv | 43,74 |
| dados/online_retail.parquet | 3,39 |
| dados/online_retail_limpo.parquet | 4,27 |
| dados/online_retail_vendas.parquet | 3,95 |
| dados/online_retail_cancelamentos.parquet | 0,19 |
| **Total dos arquivos de dados gerados** | **55,55** |

Na execução de referência, o CSV levou 1,4821 s para leitura e o Parquet, 0,4852 s (média de três leituras). A redução de armazenamento foi de 92,25%, com razão de tempos de aproximadamente 3,05. Os tamanhos dizem respeito aos arquivos gerados localmente, não ao arquivo original distribuído pela UCI. Os tempos dependem do ambiente computacional.

## Metodologia

1. Importação integral da base com Pandas e ucimlrepo.
2. Comparação de armazenamento e leitura entre CSV e Parquet (PyArrow, compressão Snappy).
3. Diagnóstico de valores ausentes, duplicatas, tipos de dados, preços e quantidades não positivos e documentos de cancelamento.
4. Remoção de 5.268 duplicatas completas, padronização de tipos, separação de cancelamentos e filtragem das vendas válidas. Identificações de clientes ausentes são preservadas para análises que não dependem delas.
5. Avaliação da necessidade de normalização: preservação das unidades originais, pois os indicadores financeiros precisam manter interpretação comercial e não há modelos dependentes de distância.
6. Estatística descritiva, histogramas, boxplots e identificação de valores extremos por IQR, sem exclusão automática dos extremos.
7. Investigação de hipóteses por Kruskal-Wallis, Pareto, Gini, curva de Lorenz e qui-quadrado, com avaliação de tamanhos de efeito.
8. Análise financeira dos cancelamentos, classificação ABC, conclusões e recomendações de negócio.

## Principais resultados

| Hipótese | Resultado |
|---|---|
| H1 — Variação temporal | Kruskal-Wallis: H = 86,1990; p = 9,23 × 10⁻¹⁴; tamanho de efeito = 0,2639. Diferenças entre distribuições diárias dos meses. |
| H2 — Concentração da receita | Gini = 0,7596; os 20% maiores códigos concentram 79,23% da receita dos meses completos. |
| H3 — Diferenças entre países | Kruskal-Wallis: H = 392,1133; p = 5,81 × 10⁻⁷⁵; tamanho de efeito = 0,0199. Diferença global pequena. |
| H4 — Cancelamentos | Qui-quadrado = 38,1834; p = 7,29 × 10⁻⁵; V de Cramér = 0,0392. Associação muito fraca. |

Os testes inferenciais usam nível de significância nominal de 5% e caráter exploratório. Os valores-p devem ser interpretados considerando possíveis dependências entre observações e múltiplas análises.

| Indicador financeiro (período integral) | Resultado |
|---|---:|
| Faturamento bruto | £10.642.110,80 |
| Valor dos cancelamentos | £893.979,73 |
| Receita líquida estimada | £9.748.131,07 |
| Impacto financeiro dos cancelamentos | 8,40% |
| Pedidos válidos | 19.960 |
| Ticket médio | £533,17 |
| Ticket mediano | £303,30 |

A classificação ABC dos meses completos identifica 812 códigos da classe A (20,72% dos códigos), responsáveis por 80,02% da receita analisada. Recomenda-se investigar os itens prioritários, planejar estoques e campanhas com base nos padrões temporais e investigar períodos com maior impacto financeiro dos cancelamentos.

## Ambiente e dependências

Ambiente da execução registrada: **Google Colab**, Python **3.13.18**.

| Biblioteca | Versão |
|---|---|
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| matplotlib | 3.10.0 |
| seaborn | 0.13.2 |
| scipy | 1.16.3 |
| pyarrow | 23.0.1 |
| ucimlrepo | 0.0.7 |

As dependências estão registradas em `requirements.txt`.

## Organização do repositório

```text
Av3-big-data/
├── AV3_BIG_DATA.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── resultados/
    ├── graficos/                # 12 gráficos PNG
    ├── tabelas/                 # 15 tabelas CSV
    ├── metadados.json           # ambiente e volumetria
    └── inventario_arquivos.csv  # inventário da execução
```

A pasta `dados/` e os ZIPs são gerados durante a execução e não são versionados. Os gráficos e tabelas exportados correspondem às respectivas etapas do notebook; os nomes dos arquivos identificam as análises.

## Como executar

### Google Colab (recomendado)

1. Acesse o [notebook no Google Colab](https://colab.research.google.com/github/rheifas/Av3-big-data/blob/main/AV3_BIG_DATA.ipynb) ou importe o arquivo `.ipynb` manualmente.
2. Execute a célula de instalação de bibliotecas. Para reproduzir as versões registradas, envie também `requirements.txt` ao ambiente e instale com `%pip install -r requirements.txt` antes das importações.
3. Execute as células de cima para baixo, usando **Ambiente de execução → Executar tudo**.
4. Aguarde a importação automática da base UCI, a preparação e as análises.
5. Os arquivos serão gerados em `dados/` e `resultados/`. A última célula compacta os resultados e oferece o download do ZIP.

### Ambiente Jupyter local (alternativo)

Clone o repositório ou baixe seus arquivos. Na pasta do projeto, em um ambiente Python compatível, execute:

```bash
pip install -r requirements.txt
pip install notebook
jupyter notebook
```

Abra `AV3_BIG_DATA.ipynb` e execute as células em ordem. A conexão com a internet é necessária para obter o dataset. O ZIP final ficará no diretório de execução. A execução local não foi validada independentemente.

## Evidências e resultados exportados

- [Comparação CSV e Parquet](resultados/tabelas/comparacao_formatos.csv)
- [Auditoria da qualidade](resultados/tabelas/auditoria_qualidade.csv)
- [Estatística descritiva](resultados/tabelas/estatistica_descritiva.csv)
- [Testes estatísticos](resultados/tabelas/testes_estatisticos.csv)
- [Curva de Lorenz](resultados/graficos/curva_lorenz.png)
- [Indicadores financeiros](resultados/tabelas/indicadores_financeiros.csv)
- [Impacto dos cancelamentos](resultados/graficos/impacto_cancelamentos.png)
- [Classificação ABC](resultados/tabelas/resumo_abc.csv)
- [Metadados](resultados/metadados.json) e [inventário](resultados/inventario_arquivos.csv)

## Limitações

A base é histórica e representa apenas uma empresa. A falta de identificadores de clientes limita análises individuais; duplicatas podem representar compras legítimas e extremos podem corresponder a operações atacadistas. Os cancelamentos não podem ser vinculados com segurança a todas as vendas originais. A receita líquida estimada não representa lucro nem resultado contábil. Alguns códigos representam serviços ou encargos, e devem ser diferenciados de mercadorias antes de decisões de estoque. Um ciclo anual não confirma sazonalidade recorrente. Os testes estatísticos são exploratórios e sujeitos a possíveis dependências temporais e compras repetidas.
