# Análise Financeira com Python — ClearBank

Notebook em Python que analisa as transações de clientes da ClearBank, uma fintech fictícia. Ele lê um arquivo CSV, descarta os registros inválidos, calcula as métricas de cada mês e aponta as transações suspeitas (acima de R$ 10.000,00).

## Arquivos

- `analise_financeira.ipynb`: notebook com o código e as saídas
- `transacoes.csv`: dados de entrada (fictícios)
- `relatorio.json`: resultado da análise

## Como executar

É preciso ter Python 3.10 ou superior. O código usa só módulos nativos.

**Google Colab**

1. Abra o `analise_financeira.ipynb` no [Colab](https://colab.research.google.com).
2. Envie o `transacoes.csv` pelo painel **Arquivos**.
3. Rode todas as células em ordem.

**Jupyter Notebook**

1. Baixe o repositório e instale o Jupyter com `pip install notebook`.
2. Abra o `analise_financeira.ipynb`, deixando o `transacoes.csv` na mesma pasta.
3. Rode todas as células em ordem.

## O que o notebook gera

- Resumo da limpeza: linhas lidas, válidas e inválidas
- Relatório mensal: quantidade, créditos, débitos, saldo, média, maior e menor valor
- Lista de transações suspeitas
- Arquivo `relatorio.json` com o resultado completo
