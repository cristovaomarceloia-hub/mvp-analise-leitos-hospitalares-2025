**LEITOS HOSPITALARES NO BRASIL EM 2025**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1VhORquKTVS0oZV--vdK1gAWZo6OmAfeK?usp=sharing)

Marcelo Cristovão da Cunha · Pós-graduação em Ciência de Dados e Analytics · PUC-Rio

**MVP da disciplina Análise de Dados e Boas Práticas**

O Sudeste concentrou 35,82% dos leitos SUS do Brasil, a maior participação entre as regiões. Dentro do próprio Sudeste, 58,94% dos leitos estavam vinculados ao SUS, a menor proporção regional. O projeto investiga essa diferença entre volume e proporção com os registros mensais de janeiro a dezembro de 2025.
Perguntas da análise
- H1. **Como se distribuem os leitos existentes e os vinculados ao SUS entre as cinco regiões brasileiras? Qual é a diferença entre os estoques regionais?**
  
- H2. **Qual é a proporção de leitos SUS no estoque de cada região? Onde essa proporção é maior e menor?**
  
| Região | Média mensal de leitos existentes | Média mensal de leitos SUS | SUS no estoque da região |
|---|---:|---:|---:|
| Sudeste | 213.385,92 | 125.771,17 | 58,94% |
| Nordeste | 137.331,17 | 106.689,42 | 77,69% |
| Sul | 82.497,67 | 57.666,83 | 69,90% |
| Centro-Oeste | 47.055,00 | 30.066,08 | 63,90% |
| Norte | 39.512,00 | 30.960,75 | 78,36% |
| **Brasil** | **519.781,75** | **351.154,25** | **67,56%** |

O Norte teve o menor estoque total e a maior proporção de leitos SUS. A diferença entre Norte e Sudeste foi de 19,42 pontos percentuais. As cinco regiões mantiveram a mesma ordem de participação do SUS nos 12 meses.

Os valores decimais decorrem da média dos estoques mensais. O percentual nacional foi calculado a partir dos totais do país. Os valores foram arredondados apenas para exibição.
Fonte e dados
O Ministério da Saúde disponibiliza a base Hospitais e Leitos (2025) no Portal de Dados Abertos do SUS.

O [CSV utilizado na análise](./leitos_regioes_2025.csv) preserva os 86.147 registros de 7.369 estabelecimentos e reúne seis das 35 colunas originais. Cada linha representa um estabelecimento em uma competência mensal. O arquivo usa UTF-8 e ponto e vírgula como separador.

| Variável | Significado |
|---|---|
| `COMP` | Ano e mês de referência, no formato AAAAMM |
| `REGIAO` | Região geográfica do estabelecimento |
| `UF` | Sigla da unidade da Federação |
| `CNES` | Identificador do estabelecimento, tratado como texto para preservar zeros à esquerda |
| `LEITOS_EXISTENTES` | Total de leitos cadastrados na competência |
| `LEITOS_SUS` | Parcela dos leitos cadastrados vinculada ao SUS |

Limites da análise

Os dados descrevem leitos cadastrados. A base não informa quantas vagas estavam livres ou em funcionamento em determinada data. Como os volumes não foram ajustados pela população, não permitem avaliar a suficiência de leitos por habitante. Uma extensão possível é calcular leitos por 10 mil habitantes com dados populacionais do mesmo período.
