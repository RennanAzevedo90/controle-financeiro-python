# Controle Financeiro (Python)

Aplicativo de terminal para controle financeiro pessoal. Registra ganhos e gastos, mostra o saldo, avisa quando um gasto ultrapassa o limite definido e guarda tudo em um arquivo de texto.

## Funcionalidades

- Ver o saldo atual e o histórico de movimentações
- Adicionar ganhos (receitas) com descrição
- Adicionar gastos (despesas) com descrição
- Alerta quando um gasto ultrapassa o limite mensal (padrão: R$ 1.000,00), com pedido de confirmação
- Estatísticas: total de ganhos, total de despesas e maior despesa
- Ajustar o limite de gastos
- Zerar o histórico para começar um novo mês
- Salvamento automático em `historico.txt`; os dados são carregados sempre que o programa é aberto

## Tecnologias

- Python 3
- Apenas a biblioteca padrão (módulo `os`), sem instalar nada extra

## Como rodar

1. Instale o [Python 3](https://www.python.org/downloads/)
2. Clone este repositório:
   ```
   git clone https://github.com/RennanAzevedo90/controle-financeiro-python.git
   ```
3. Entre na pasta e execute o programa:
   ```
   cd controle-financeiro-python
   python finanças.py
   ```

## Como usar

Ao abrir, o programa mostra um menu numerado. Digite o número da opção desejada:

1. Ver saldo e histórico
2. Adicionar ganho
3. Adicionar gasto
4. Ver estatísticas detalhadas
5. Ajustar o limite de gastos
6. Zerar o histórico (novo mês)
7. Sair

## O que pratiquei neste projeto

- Variáveis, listas e condicionais
- Laço `while` com menu interativo
- Funções para organizar o código
- Leitura e escrita de arquivos de texto
- Manipulação de strings (`split`, `replace`, `strip`) para ler os valores do histórico
- Formatação de valores em reais com f-strings

## Melhorias futuras

- Tratar entradas inválidas (por exemplo, texto no lugar de número)
- Salvar também o limite de gastos
- Trocar o arquivo de texto por um banco de dados SQLite
- Dividir o código em mais de um arquivo
