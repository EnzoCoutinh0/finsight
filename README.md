# FinSight

Site que lê o extrato do banco em CSV ou PDF, separa os gastos por categoria e mostra onde dá para economizar. No fim, gera um relatório em PDF.

O extrato é processado no próprio navegador e não é enviado para nenhum servidor.

## Como rodar

```bash
python -m http.server 5517
```

Abra http://localhost:5517 e clique em "Ver com dados de exemplo" ou arraste o CSV do seu banco.

## Estrutura

| Arquivo | Função |
|---|---|
| `js/parser.js` | Lê o CSV: detecta delimitador, colunas, formatos BR/US, débito/crédito, fatura de cartão |
| `js/pdfreader.js` | Lê extratos em PDF (pdf.js): remonta as linhas e reconhece data, descrição e valor |
| `js/report.js` | Gera o relatório em PDF (jsPDF): KPIs, score, gráficos, 50/30/20, categorias, insights e transações |
| `js/categorizer.js` | Regras por palavra-chave + aprendizado com as correções do usuário (localStorage) |
| `js/insights.js` | Métricas, score de saúde financeira, regra 50/30/20 e geração de insights |
| `js/charts.js` | Gráficos (rosca, barras mensais, fluxo acumulado) |
| `js/app.js` | Fluxo da interface, filtros, menu de recategorização, exportação |
| `js/sample.js` | Gera um extrato de exemplo com 3 meses |

## Formatos de CSV suportados

- Separadores `;` `,` tab `|`, codificação UTF-8 ou Latin-1
- Valores `1.234,56`, `1,234.56`, `(123,45)`, `123,45 D`
- Coluna única de valor, colunas separadas de Débito/Crédito, ou coluna Tipo (D/C)
- Linhas de cabeçalho/preâmbulo do banco e linhas de "SALDO" são ignoradas
- Fatura de cartão (ex.: Nubank `date,title,amount`) é detectada automaticamente

## Extratos em PDF

- Datas `05/10/2026`, `05/10` ou `05 OUT`; valores `1.234,56`, `-R$ 12,00`, `45,90 D`
- Linhas sem data herdam a data anterior (extratos agrupados por dia)
- Linhas de saldo, totais e limites são ignoradas; se o PDF não tiver sinais, entradas como salário e estorno viram receitas e o resto vira gasto
- PDFs escaneados (imagem) e protegidos por senha não são lidos. Nesses casos, use o CSV. Como cada banco monta o PDF de um jeito, confira as transações depois de importar.
- O botão "PDF de exemplo" gera um extrato fictício para testar a importação.
