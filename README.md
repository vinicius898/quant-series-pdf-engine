# 📈 Quant Series Engine: Pipeline de Previsão de Ativos e Automação de Relatórios

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![Gradio](https://img.shields.io/badge/Gradio-Web_App-orange?style=for-the-badge&logo=gradio)
![LightGBM](https://img.shields.io/badge/LightGBM-Machine_Learning-green?style=for-the-badge)
![StatsForecast](https://img.shields.io/badge/StatsForecast-Econometria-red?style=for-the-badge)
![FPDF2](https://img.shields.io/badge/FPDF2-PDF_Automation-lightgrey?style=for-the-badge)


<img width="1365" height="604" alt="brave_screenshot_63d06e2d43960e5bb9 gradio live" src="https://github.com/user-attachments/assets/f59f5f73-a996-4e91-b42f-b8a22b9e80a7" />

<img width="641" height="589" alt="Captura de tela_2-8-2026_205644_" src="https://github.com/user-attachments/assets/c24abec4-f399-480c-87d6-9661731cbd3c" />


## 📌 Visão Executiva

Este projeto consolida um **pipeline quantitativo de ponta a ponta**, demonstrando a transição de um ambiente de pesquisa acadêmica (focado em rigor estatístico e econométrico) para um **produto de dados interativo** voltado para o usuário final.

O motor quantitativo realiza a extração automatizada de dados financeiros e macroeconômicos, executa engenharia de *features*, e coloca algoritmos clássicos e de *Machine Learning* para competir em uma janela de testes (*horse-race*), entregando o resultado final em uma interface web e um relatório executivo em PDF.

## 🎯 O Problema Resolvido
Em mesas de operação e consultorias quantitativas, o analista perde muito tempo rodando scripts estáticos e formatando relatórios manuais. Esta aplicação resolve isso empacotando:
1. **Modelagem Multivariada:** Uso de variáveis exógenas (Taxa Selic e PTAX) para explicar o comportamento de ativos.
2. **Avaliação Out-of-Sample:** Teste cego dinâmico ($h=30$ dias) para garantir a validade preditiva, penalizando *overfitting*.
3. **Escala e Comodidade:** Uma interface Web onde qualquer pessoa, sem saber programar, pode gerar previsões e fazer o download de um laudo técnico gerado automaticamente.

---

## 🏗️ Arquitetura do Projeto

O portfólio está dividido em duas fases que mostram a evolução do desenvolvimento:

### Fase 1: Rigor Estatístico & Research
Foco na formulação matemática, validação de premissas (Testes de Raiz Unitária) e documentação formal.
*   **Ferramentas:** `statsmodels`, `scikit-learn`.
*   **Modelagem Clássica:** Implementação de modelos autorregressivos (ARIMAX).
*   **Tipografia Acadêmica:** Elaboração de laudos estruturados utilizando **LaTeX** para máxima qualidade visual.

### Fase 2: Engenharia de Software & Web App
Transformação do script de pesquisa em uma aplicação interativa que reage em tempo real.
*   **Integração de APIs:** Ingestão dinâmica de dados via `yfinance` e `python-bcb` (Banco Central do Brasil).
*   **Horse-Race:** Competição automatizada entre o modelo econométrico (AutoARIMA) e Machine Learning (LightGBM) com base no *Root Mean Squared Error (RMSE)*.
*   **Deploy (Gradio):** Interface de usuário (UI) simplificada e altamente visual.
*   **Exportação Automática:** Geração on-the-fly de relatórios em PDF através da biblioteca `fpdf2`.

---

## 🚀 Como Executar a Aplicação Localmente

Caso deseje rodar a aplicação em sua própria máquina, siga os passos abaixo:

1. Clone o repositório:
```bash
git clone [https://github.com/vinicius898/quant-series-pdf-engine.git](https://github.com/vinicius898/quant-series-pdf-engine.git)
cd quant-series-pdf-engine


