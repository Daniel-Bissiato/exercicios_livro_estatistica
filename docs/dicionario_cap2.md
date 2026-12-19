# Dicionário de Dados - Análise de Futebol

## 1. Descrição do Dataset

O dataset contém informações sobre jogadores de futebol, incluindo seus respectivos times, anos de referência, gols marcados, faltas cometidas e cartões recebidos.

## 2. Estrutura dos Dados

| Campo | Tipo | Descrição |
|---|---|---|
| `nome_jogador` | String | Nome do jogador de futebol (fictício). Pode se repetir para diferentes anos ou times.
| `time` | String |Nome do time de futebol onde o jogador atuou naquele ano.
| `ano` | Inteiro | Ano de atuação do jogador pelo respectivo time.
| `gols_marcados` |  Inteiro | Número de gols marcados pelo jogador na temporada especificada.
| `faltas_cometidas` | Inteiro | Quantidade de faltas cometidas pelo jogador naquela temporada.
| `cartoes_amarelos` | Inteiro | Número de cartões amarelos recebidos pelo jogador no respectivo ano.
| `cartoes_vermelhos` | Inteiro | Número de cartões vermelhos recebidos pelo jogador no respectivo ano.

## 3. Informações Gerais

- **Período dos dados:** 2015 a 2024.
- **Modalidade:** Futebol.
- **Formato do arquivo:** CSV.
- **Bibliotecas utilizadas:** Pandas e Matplotlib.

## 4. Observações

As colunas e variáveis do CSV foram mantidas conforme a estrutura do dataset original apresentado no livro.

Como não foi possível localizar o arquivo original, um novo dataset foi criado com auxílio de IA.

Os registros adicionais foram gerados artificialmente para fins educacionais e de prática, não representando estatísticas oficiais do futebol.