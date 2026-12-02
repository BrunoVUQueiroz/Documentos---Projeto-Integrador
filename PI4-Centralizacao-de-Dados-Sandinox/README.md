# PI 4 — Centralização dos Dados de Importação (Sandinox)

**Empresa parceira:** Sandinox Biomateriais
**Documento:** [PI4_Relatorio_Final_Sandinox.docx](./PI4_Relatorio_Final_Sandinox.docx) (relatório final)
**Data:** junho/2026

## Equipe

- Bruno Vinicius Urias Queiroz
- Gislaine Oliveira Takushi
- Mariana Borges Curvêlo
- Victor Perillo Rodrigues Sampaio
- Vinicius Montanini Pierote

## Resumo

A Sandinox controlava 781 processos de importação em planilhas Excel
descentralizadas. O PI 4 substituiu esse controle manual por um pipeline de dados,
um banco centralizado, dashboards em Power BI e um sistema web próprio.

**Problema:** sem um pipeline de dados estruturado, o histórico de importações não
vira informação útil para decidir compras, preços e estoque.

## Entregas

| Entrega | Descrição |
|---------|-----------|
| Pipeline ETL | KNIME: lê as planilhas e o câmbio do BACEN, limpa, padroniza e carrega no banco |
| Banco de dados | PostgreSQL (fluxos estruturados) e MongoDB (fichas técnicas de materiais) |
| Dashboards | Power BI: custos por processo, logística e prazos, estoque e câmbio |
| Sistema Sandinox | FastAPI e HTML/CSS/JS, com os módulos Materiais, Importação, Operacional, Administrativo e Colaborativo |
| Integrações | ERP, Oracle, e-mail e Siscomex |

## Principais achados da análise exploratória

- Cerca de 20% dos processos concentram 80% dos custos (curva ABC).
- O volume de embarques tem sazonalidade, o que motivou alertas de antecipação de compra.
- Cerca de 15% dos registros brutos estavam incompletos ou inconsistentes.

## Conteúdo do relatório

1. Introdução
2. Apresentação da empresa
3. Descrição e análise do problema (SWOT e diagnóstico)
4. Planejamento estratégico (objetivos SMART, BSC e 5W2H)
5. Metodologia e fonte de dados (pipeline ETL e EDA)
6. Desenvolvimento do protótipo (arquitetura, funcionalidades, UX e ferramentas)
7. Testes e validações
8. Conclusão, referências e anexos (atas, dicionário de dados, 5W2H completo)

> **Observação:** nesta versão do arquivo, a seção 7 (Testes e Validações) e a
> Conclusão ainda trazem o texto-modelo do guia, sem o conteúdo final.
