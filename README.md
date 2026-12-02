# Documentação — Projetos Integradores

Documentação dos Projetos Integradores (PI) do 1º ao 6º semestre e do Trabalho de
Graduação do curso de **Ciência de Dados para Negócios** da **FATEC Votorantim**
(Centro Paula Souza).

## Visão geral

| PI | Tema | Projeto / Empresa | Arquivo | Status |
|----|------|-------------------|---------|--------|
| [PI 1](./PI1-Compreendendo-o-Negocio) | Compreendendo o Negócio | G.E.I Flow (empresa fictícia) | PDF | ✅ Disponível |
| [PI 2](./PI2-Visualizacao-de-Dados) | Visualização de Dados | G.E.I Flow (empresa fictícia) | PDF | ✅ Disponível |
| [PI 3](./PI3-Prototipo-ImportFlow-Sandinox) | Análise dos dados de importação | Sandinox Biomateriais | Notebook (.ipynb) | ✅ Disponível |
| [PI 4](./PI4-Centralizacao-de-Dados-Sandinox) | Centralização dos dados de importação | Sandinox Biomateriais | DOCX | ✅ Disponível |
| [PI 5](./PI5-Previsao-de-Estoque-Sandinox) | Previsão de Estoque | Sandinox Biomateriais | DOCX | ✅ Disponível |
| [PI 6](./PI6) | A definir | — | — | ⏳ Sem informações ainda |
| [TG](./TG) | Portfólio Integrador | Trajetória do PI 1 ao PI 6 | PDF | 📝 Em revisão |

## Linha do tempo

- **PI 1 e PI 2 — G.E.I Flow:** concepção de uma plataforma que conecta empresas
  e fornecedores. O PI 1 define o negócio (missão, mercado, concorrentes, SWOT,
  5W2H, BSC); o PI 2 trabalha persona, Design Thinking, marketing (4 P's, 5 A's),
  projeções e dashboard.
- **PI 3 a PI 5 — Sandinox Biomateriais:** a partir do PI 3 houve troca de empresa e de grupo.
  - **PI 3:** análise dos dados de importação: modelagem em SQL, cálculo do custo unitário final (CUF) e indicadores, apresentados no protótipo ImportFlow.
  - **PI 4:** pipeline ETL no KNIME, PostgreSQL, Power BI e sistema próprio em FastAPI.
  - **PI 5:** previsão de demanda e estoque com Machine Learning (Random Forest).
- **PI 6:** ainda sem informações sobre o escopo.

## Estrutura do repositório

```
.
├── README.md
├── PI1-Compreendendo-o-Negocio/
│   ├── README.md
│   └── PI1_GEIFlow_Compreendendo_o_Negocio.pdf
├── PI2-Visualizacao-de-Dados/
│   ├── README.md
│   └── PI2_GEIFlow_Visualizacao_de_Dados.pdf
├── PI3-Prototipo-ImportFlow-Sandinox/
│   ├── README.md
│   └── PI3_ImportFlow_Prototipo_Sandinox.ipynb
├── PI4-Centralizacao-de-Dados-Sandinox/
│   ├── README.md
│   └── PI4_Relatorio_Final_Sandinox.docx
├── PI5-Previsao-de-Estoque-Sandinox/
│   ├── README.md
│   └── PI5_Relatorio_Tecnico_Sandinox.docx
├── PI6/
│   └── README.md            (a definir)
└── TG/
    ├── README.md
    └── TG_Bruno_Queiroz_versao_preliminar.pdf
```

## Como adicionar um novo documento

1. Coloque o arquivo na pasta do PI correspondente, usando o padrão de nome
   `PI<n>_<Projeto>_<Tema>.<ext>`.
2. Se o tema do PI ainda não estiver no nome da pasta, renomeie-a
   (ex.: `PI6` → `PI6-<Tema>`) e atualize os links deste README.
3. Atualize o `README.md` da pasta com o resumo e os integrantes.
4. Atualize a tabela **Visão geral** acima.

> ⚠️ Dados brutos das empresas parceiras (ex.: Sandinox), tokens e senhas
> **não** devem ser versionados neste repositório.
