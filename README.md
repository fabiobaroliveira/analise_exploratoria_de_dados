# Frota nacional de veículos: análise exploratória

Análise da frota brasileira a partir de dados públicos do Ministério dos Transportes ([dados.transportes.gov.br](https://dados.transportes.gov.br)), com registros por UF, município, marca/modelo e ano de fabricação.

## Notebooks

| Notebook | O que faz | Base |
|---|---|---|
| [analise_exploratoria_frota_nacional.ipynb](analise_exploratoria_frota_nacional.ipynb) | Frota por estado e ano de fabricação, com gráficos | Dezembro/2024 |
| [consulta_extracao_frota_alfa_romeo.ipynb](consulta_extracao_frota_alfa_romeo.ipynb) | Extrai os registros da Alfa Romeo | Dezembro/2024 |
| [extracao_fiat_2025.ipynb](extracao_fiat_2025.ipynb) | Extrai os registros FIAT ligados a 2025 | Abril/2025 |

## Principais números (dezembro/2024)

- Mais de 21 milhões de linhas e 37 mil descrições diferentes de marca/modelo.
- São Paulo concentra 27% da frota, seguido por Minas Gerais (11%) e Paraná (7%).
- 2011 é o ano de fabricação com mais veículos na frota (4,8%).

## Limitações

- As marcas não estão padronizadas: o mesmo fabricante aparece grafado de formas diferentes.
- A frota por ano de fabricação não equivale às vendas daquele ano.

## Como executar

Abra um notebook no Google Colab e rode as células em ordem. A base é baixada direto do portal (cerca de 128 MB).

## Ferramentas

Python, pandas, NumPy, Matplotlib.
