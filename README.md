# ⚽ Scouting Report — Estatística em Campo

> Projeto Final da disciplina de **Probabilidade & Estatística** — Grupo 04

---

## 📋 Sobre o Projeto

Este projeto consiste em uma **apresentação de slides interativa**, desenvolvida inteiramente em HTML puro (sem frameworks), que realiza um raio-x estatístico de **17.898 jogadores** de futebol ao estilo das cartas do **FIFA Ultimate Team**.

A proposta é aplicar conceitos de probabilidade e estatística de forma visual e narrativa, usando dados reais da Premier League/FIFA, entregando os resultados em um formato elegante de *slide deck* navegável diretamente no navegador — **compatível com desktop e dispositivos móveis**.

---

## 👥 Equipe

| Nome | Papel |
|---|---|
| Mauro Cahu | Integrante do Grupo 04 |
| Pedro Paulo | Integrante do Grupo 04 |
| Renato Vasconcellos | Integrante do Grupo 04 |
| Vinicius Dantas | Integrante do Grupo 04 |

**Orientador:** Prof. Everton Dias

---

## 📊 Dataset

| Informação | Detalhe |
|---|---|
| **Fonte** | Kaggle — `data-liga-premiere (fifa_players.csv)` |
| **Registros originais** | 17.954 |
| **Registros após limpeza** | 17.898 (duplicados por nome removidos) |
| **Atributos por jogador** | 45 (físicos, técnicos e demográficos) |
| **Países de origem** | 160 nacionalidades |
| **Overall médio** | 66,2 (desvio padrão de 6,97 pontos) |

---

## 📚 Conteúdo dos Slides

A apresentação é dividida em **14 slides** que cobrem os seguintes tópicos:

| # | Slide | Conteúdo |
|---|---|---|
| 01 | **Kick-Off** | Capa / Introdução ao projeto |
| 02 | **Escalação dos Dados** | Visão geral do dataset e processo de limpeza |
| 03 | **Probabilidade** | 5 perguntas de probabilidade simples (nacionalidade e pé preferido) |
| 04 | **Condicional & Bayes** | Probabilidade condicional e Teorema de Bayes |
| 05 | **Idade em Campo** | Variáveis aleatórias — análise do perfil etário |
| 06 | **Overall — Distribuição** | Análise da distribuição da nota overall dos jogadores |
| 07 | **Distribuições Discretas** | Aplicações de distribuições discretas ao dataset |
| 08 | **Distribuições Contínuas** | Aplicações de distribuições contínuas ao dataset |
| 09 | **Teorema Central do Limite** | Demonstração do TCL com os dados de futebol |
| 10 | **Intervalos de Confiança** | Estimação por IC das variáveis de interesse |
| 11 | **Teste de Hipótese** | Testes de hipótese aplicados ao dataset |
| 12 | **Correlação** | Análise de correlação entre atributos dos jogadores |
| 13 | **Regressão** | Modelo de regressão aplicado aos dados |
| 14 | **Conclusão** | Síntese dos achados estatísticos |

---

## 🎯 Destaques Estatísticos

### Probabilidade
- **P(Brasileiro)** = 4,65% — Apenas 1 em 21 jogadores é brasileiro
- **P(Brasileiro ∪ Canhoto)** = 26,58%
- **P(Brasileiro ∩ Canhoto)** = 1,31% — Combinação bem mais rara
- **P(Canhoto | Brasileiro)** = 28,12% — Teorema de Bayes aplicado
- **P(Brasileiro | Canhoto)** = 5,62%

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Uso |
|---|---|
| **HTML5** | Estrutura de toda a aplicação (single-file) |
| **CSS3** | Estilização com variáveis CSS, gradientes, animações e responsividade mobile/desktop |
| **JavaScript (Vanilla)** | Navegação entre slides, barra de progresso, controle por teclado |
| **Google Fonts** | Fontes `Anton`, `Space Mono` e `Manrope` |

> ⚠️ **Não há dependências externas de frameworks ou bibliotecas JavaScript.** Todo o código reside em um único arquivo `index.html`.

---

## 🎨 Design

A apresentação foi inspirada no visual do **FIFA Ultimate Team**, com:

- **Logo SVG** exclusiva com o número e nome do **Grupo 04** em destaque na capa, desenhada no estilo de carta FIFA
- Paleta de cores escura (**deep green** `#081C13`) com detalhes em **ouro** (`#E8B94D`) e **verde gramado** (`#4ADE80`)
- Grid de fundo estilo campo de futebol
- Cards no estilo de cartas FIFA com silhueta de jogador em arte vetorial original
- Tipografia display (`Anton`) para os números e títulos de impacto
- Animações suaves de transição entre slides

---

## ▶️ Como Executar

Não requer instalação ou servidor. Basta:

1. **Clonar ou baixar** este repositório
2. **Abrir o arquivo** `index.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari)

---

## ⌨️ Navegação

### 🖥️ Desktop

| Ação | Controle |
|---|---|
| Próximo slide | `↓` / `→` / `Page Down` / `Espaço` / Botão `↓` na tela |
| Slide anterior | `↑` / `←` / `Page Up` / Botão `↑` na tela |
| Ir para slide específico | Clique nos **dots** na lateral direita |
| Primeiro slide | `Home` |
| Último slide | `End` |
| Navegar com scroll | Role o mouse (wheel) |

### 📱 Mobile / Tablet

| Ação | Controle |
|---|---|
| Próximo slide | Deslize o dedo **para cima** (swipe up) |
| Slide anterior | Deslize o dedo **para baixo** (swipe down) |
| Próximo / Anterior | Botões `↑` e `↓` no canto inferior direito |

---

## 📁 Estrutura do Projeto

```
dataset final fifa/
├── index.html          # Arquivo principal — toda a aplicação (inclui logo SVG do Grupo 04)
├── dataset.ipynb       # Notebook Jupyter com o dataset e análises exploratórias
├── README.md           # Este arquivo
└── (gráficos e imagens embutidos em base64 dentro do HTML)
```

---

## 📱 Compatibilidade

| Plataforma | Suporte |
|---|---|
| 🖥️ Desktop (Chrome, Firefox, Edge, Safari) | ✅ Completo |
| 📱 Mobile (Android / iOS) | ✅ Responsivo — layout adaptado para telas pequenas |
| 🔄 Orientação | Retrato e paisagem |
| 🌐 Conexão | Funciona **100% offline** (sem dependências externas) |

---

## 📓 Notebook de Análise

O arquivo [`dataset.ipynb`](./dataset.ipynb) contém o dataset utilizado como base para toda a análise estatística do projeto. Nele estão presentes:

- **Dados brutos** dos jogadores extraídos do Kaggle (`data-liga-premiere / fifa_players.csv`)
- **Limpeza e tratamento** dos dados (remoção de duplicatas, padronização de atributos)
- **Análise exploratória** das variáveis físicas, técnicas e demográficas dos 17.898 jogadores
- **Cálculos estatísticos** que fundamentam os slides da apresentação

> 💡 Para executar o notebook, é necessário ter o **Python 3** e o **Jupyter Notebook** (ou JupyterLab) instalados.

---

## 📝 Observações

- As imagens dos gráficos e visualizações estão **embutidas em Base64** diretamente no HTML, garantindo que a apresentação funcione **offline** e sem dependências externas de arquivos.
- O projeto foi desenvolvido como trabalho de conclusão da disciplina de **Estatística I e II** da especialização em **Engenharia e Análise de Dados**.

---

*Grupo 04 — Estatística em Campo · Prof. Everton Dias*
