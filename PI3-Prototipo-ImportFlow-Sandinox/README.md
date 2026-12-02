# PI 3 — Análise dos Dados de Importação (Sandinox)

**Empresa parceira:** Sandinox Biomateriais
**Arquivo:** [PI3_ImportFlow_Prototipo_Sandinox.ipynb](./PI3_ImportFlow_Prototipo_Sandinox.ipynb) (notebook Google Colab)
**Ano:** 2025

## Resumo

A partir do PI 3, o grupo e a empresa parceira mudaram: o trabalho passou a ser
feito com a Sandinox. O foco do PI foi o conteúdo de análise de dados, e não o
protótipo em si:

- modelagem dos dados de importação em tabelas relacionadas (processos, invoices, custos e itens), com SQL;
- regra de rateio de impostos, taxas e frete para obter o **Custo Unitário Final (CUF)** de cada item;
- indicadores calculados com pandas: totais anuais, evolução ano a ano, os dez principais materiais e uma visão comercial;
- dados sintéticos de 2020 a 2025, calibrados com os totais anuais da empresa.

O **Sandinox ImportFlow**, uma aplicação Flask, foi só o meio de apresentar
essas análises.

## Funcionalidades do protótipo

- Cadastro de processos de importação (número, canal, modal, data).
- Registro de invoices, custos dinâmicos (impostos, taxas, frete) e itens importados.
- Cálculo do **Custo Unitário Final (CUF)** de cada item, com rateio de impostos e frete.
- Dashboards de **Importações** e **Comercial** (evolução anual, top 10 materiais, totais).
- Gerador de dados sintéticos de 2020 a 2025, calibrado com os totais anuais da empresa.

## Tecnologias

| Camada | Tecnologia |
|--------|------------|
| Backend | Python, Flask, pandas |
| Banco de dados | SQLite (`invoices.db`) |
| Frontend | HTML5, Jinja2, CSS, JavaScript, Chart.js |
| Publicação | Google Colab + túnel ngrok |

## Estrutura do notebook

1. Instalação das bibliotecas e configuração do ngrok
2. Reset do banco de dados
3. Frontend: templates HTML (3-A) e `style.css` (3-B)
4. Backend Flask: tabelas, regras de negócio e rotas
5. Manutenção do ngrok
6. Gerador de dados sintéticos
7. Execução do servidor com link público

## Como executar

1. Abra o notebook no Google Colab.
2. Na primeira célula, substitua `SEU_TOKEN_NGROK_AQUI` pelo seu token do
   [ngrok](https://dashboard.ngrok.com/get-started/your-authtoken).
3. Execute as células em ordem e abra o link público exibido na última célula.

> O token do ngrok que estava no notebook original foi removido antes da
> publicação. Nunca versione tokens ou senhas neste repositório.

## Equipe

_A preencher._
