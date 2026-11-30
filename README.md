# 💸 Automação & Análise de Gastos Pessoais

Ferramenta em Python que lê um extrato financeiro, **categoriza as despesas automaticamente** a partir de palavras-chave e gera um **resumo por categoria** com um **gráfico de barras**.

## 🎯 O que o projeto faz

- Lê o extrato bancário (aba `Extrato` de uma planilha Excel ou um CSV).
- Classifica cada compra em uma categoria (Alimentação, Transporte, Saúde etc.) com base em regras editáveis em JSON.
- Soma os gastos por categoria, considerando apenas valores negativos (despesas).
- Mostra o resumo no console e salva um gráfico (`grafico_gastos.png`).

## 🛠️ Tecnologias

- Python 3
- [pandas](https://pandas.pydata.org/) (leitura e agrupamento dos dados)
- [matplotlib](https://matplotlib.org/) (gráfico)
- openpyxl (leitura de arquivos `.xlsx`)

## 📁 Estrutura

```
.
├── main.py                  # Ponto de entrada: carrega dados, resume e gera o gráfico
├── analytics.py             # gerar_resumo_gastos() e gerar_grafico_gastos()
├── config/
│   └── categories.json      # Regras: categoria -> palavras-chave
├── src/
│   ├── categorizer.py       # classificar_compra() e aplicar_categorias()
│   └── parser.py            # carregar_extrato() para arquivos CSV
├── graphics.py              # Reservado para evoluções
└── grafico_gastos.png       # Exemplo de gráfico gerado
```

## ⚙️ Como funciona a categorização

O arquivo `config/categories.json` define as regras. Exemplo:

```json
{
    "Alimentação": ["ifood", "restaurante", "mercado", "padaria", "mcdonalds"],
    "Transporte": ["uber", "99", "posto", "shell", "combustivel", "estacionamento"],
    "Serviços & Assinaturas": ["netflix", "spotify", "amazon", "google", "prime"],
    "Saúde": ["farmacia", "drogaria", "consulta", "laboratorio"]
}
```

A descrição de cada compra é convertida para minúsculas e comparada com as palavras-chave. A primeira categoria que casar é usada; se nenhuma casar, a compra vai para **"Outros"**.

Para criar uma nova categoria, basta adicionar uma nova chave no JSON.

## 🚀 Como executar

1. Clone o repositório e entre na pasta do projeto.

2. Instale as dependências:

   ```bash
   pip install pandas matplotlib openpyxl
   ```

3. Prepare o extrato com as colunas:

   | Coluna      | Descrição                                      |
   |-------------|------------------------------------------------|
   | `Data`      | Data da transação                              |
   | `Descricao` | Texto da transação (usado na categorização)    |
   | `Valor`     | Valor em reais (negativo = despesa)            |
   | `Categoria` | Categoria da despesa (usada no resumo/gráfico) |

4. No `main.py`, substitua `"Arquivo excel"` pelo caminho da sua planilha:

   ```python
   df_extrato = pd.read_excel(r"C:\caminho\para\sua_planilha.xlsx", sheet_name="Extrato")
   ```

5. Execute:

   ```bash
   python main.py
   ```

O resumo aparece no terminal e o gráfico é salvo como `grafico_gastos.png`.

## 📊 Exemplo de saída

```
--- Resumo de Gastos por Categoria ---
Categoria
Alimentação    ...
Transporte     ...
```

![Gráfico de gastos por categoria](grafico_gastos.png)

## 🧭 Próximos passos

- [ ] Integrar `src/parser.py` e `src/categorizer.py` ao `main.py`, para categorizar automaticamente extratos que ainda não têm a coluna `Categoria`
- [ ] Receber o caminho do arquivo por argumento de linha de comando, em vez de editar o código
- [ ] Filtrar por período (mês/ano)
- [ ] Adicionar testes automatizados
- [ ] Mover a geração do gráfico para `graphics.py`

## 👤 Autor

**Pedro Henrique**, estudante de Computação (IES Ages) em busca de estágio em desenvolvimento/QA.
