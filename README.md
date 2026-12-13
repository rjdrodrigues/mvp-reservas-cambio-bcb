# MVP — Análise de Dados e Boas Práticas

## Reservas internacionais brasileiras e taxa de câmbio (2000–2025)

**Autor:** Ricardo José Duarte Rodrigues — matrícula 4052026001139  
**Obtenção dos dados:** primeira consulta em 02/12/2026; consulta final em 13/12/2026.

## Objetivo

Análise exploratória e pré-processamento das séries diárias de reservas internacionais (SGS 13621) e taxa de câmbio dólar americano, compra (SGS 10813). O notebook verifica associações contemporâneas, compara subperíodos e decompõe aritmeticamente o equivalente nominal em reais entre o efeito de mudança do estoque em USD, a mudança cambial e a interação. Não há treinamento, validação de modelo ou inferência causal.

## Arquivos

- `MVP_Reservas_Cambio_BCB_Final.ipynb`: relatório, código Python, visualizações, dicionário, decisões, conclusões e checklist.
- `dados/`: seis respostas JSON originais (três blocos de cada série), além do `manifesto_obtencao.csv` com links da API, data, contagens e hashes SHA-256.
- `README.md`: instruções de reprodução e fontes.

## Execução no Google Colab

[Abrir o notebook validado no Google Colab](https://colab.research.google.com/drive/1SpNWePfn9aanLanfn84OMnF0CPsiQ5DU). O notebook também está disponível neste repositório.

1. Abra o notebook pelo link acima ou por [Google Colab → GitHub](https://colab.research.google.com/github/rjdrodrigues/mvp-reservas-cambio-bcb/blob/main/MVP_Reservas_Cambio_BCB_Final.ipynb).
2. Conecte a um ambiente Python 3 padrão, com Internet, sem usar credenciais ou Google Drive para buscar dados.
3. Em **Ambiente de execução → Executar tudo**, execute as células na ordem.
4. A execução integral, validada em 13/12/2026, utilizou Python 3.13.18, Requests 2.34.2, pandas 2.2.3, NumPy 2.4.6, Matplotlib 3.10.0 e IPython 7.34.0. A primeira célula registra as versões efetivas de cada nova execução. Não há operações aleatórias.
5. O notebook acessa os arquivos originais por seus endereços raw no GitHub, verifica os hashes e gera arquivos CSV na pasta `dados_mvp_bcb`.
6. Confira os testes de integridade e as dimensões da seção 5.7. Como a base pública admite revisões, os arquivos preservados e o manifesto permitem utilizar a mesma versão da base.

## Dados e licença

- [SGS 13621: Reservas internacionais, conceito caixa, total, diária](https://dadosabertos.bcb.gov.br/dataset/13621-reservas-internacionais---conceito-caixa---total---diaria) — US$ milhões.
- [SGS 10813: Taxa de câmbio livre, dólar americano (compra)](https://dadosabertos.bcb.gov.br/dataset/10813-taxa-de-cambio---livre---dolar-americano-compra) — R$/US$ no recorte.
- Período: 01/01/2000 a 31/12/2025. Fonte e mantenedor: Banco Central do Brasil. Dados sob [ODbL](https://opendatacommons.org/licenses/odbl/1-0/).

O download utiliza a [pasta de dados preservados](https://github.com/rjdrodrigues/mvp-reservas-cambio-bcb/tree/main/dados), por endereços raw do GitHub, sem dependência de arquivo pessoal ou credencial. Os dados originais são redistribuídos sob a ODbL, com atribuição ao BCB. A análise mensal usa a última data de observação comum de cada mês.

## Saídas geradas

Respostas JSON originais por bloco, `sgs_13621_origem.csv`, `sgs_10813_origem.csv`, `manifesto_obtencao.csv`, `series_diarias_integradas.csv`, `series_mensais_preparadas.csv`, `series_anuais_decomposicao.csv`. A visão mensal mantém as ausências estruturalmente necessárias no início da série.

## Situação

Execução integral em ambiente novo do Google Colab concluída em 13/12/2026: 16 células de código executadas sem erros, três figuras geradas e verificações de integridade aprovadas. A redação foi revisada e o carregamento foi adaptado para os dados preservados neste repositório. O arquivo .ipynb contém os resultados e os testes de integridade.


