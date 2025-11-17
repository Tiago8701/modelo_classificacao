# Projeto — Classificação de Resíduos com Visão Computacional

Este projeto desenvolve um modelo de **Deep Learning** capaz de classificar imagens de resíduos em duas categorias: **Orgânico** e **Reciclável**, utilizando Redes Neurais Convolucionais (CNN) com Transfer Learning.

## Objetivo

Automatizar a triagem inicial de resíduos sólidos urbanos para apoiar sistemas de coleta seletiva e reduzir impactos ambientais através de inteligência artificial.

## Estrutura

-   `data/raw/waste_classification/`: dataset original do Kaggle com imagens de treino e teste.
    -   `TRAIN/O/`: imagens de resíduos orgânicos (treino)
    -   `TRAIN/R/`: imagens de resíduos recicláveis (treino)
    -   `TEST/O/`: imagens de resíduos orgânicos (teste)
    -   `TEST/R/`: imagens de resíduos recicláveis (teste)
-   `notebooks/`: análise exploratória e treinamento do modelo.
    -   `01_eda.ipynb`: exploração e visualização dos dados
    -   `02_modelo.ipynb`: construção, treinamento e avaliação do modelo
-   `src/`: utilitários e funções auxiliares.
    -   `data_utils.py`: funções para processamento de dados

## Como usar

1. Baixe o dataset [Waste Classification Dataset](https://www.kaggle.com/datasets/techsash/waste-classification-data) do Kaggle.
2. Extraia o arquivo na pasta `data/raw/waste_classification/`.
3. Abra os notebooks na pasta `notebooks/` em Jupyter ou VS Code.
4. Execute `01_eda.ipynb` para explorar os dados.
5. Execute `02_modelo.ipynb` para treinar e avaliar o modelo.

## Resultados

-   **Acurácia no Treino:** ~94%
-   **Acurácia na Validação:** ~92%
-   **Tempo de Treinamento:** ~85 minutos (CPU)
-   **Classes:** Orgânico | Reciclável

## Tecnologia

-   **Arquitetura:** MobileNetV2 (Transfer Learning)
-   **Otimizador:** Adam
-   **Loss Function:** Categorical Crossentropy
-   **Épocas:** 10
-   **Tamanho de Entrada:** 224×224 pixels

## Requisitos

-   Python 3.8+
-   Bibliotecas: tensorflow, keras, pandas, numpy, matplotlib, seaborn, scikit-learn, pillow

## Instalação

```bash
pip install tensorflow==2.13.0
pip install keras==2.13.0
pip install pandas==2.0.0
pip install numpy==1.24.0
pip install matplotlib==3.7.0
pip install seaborn==0.12.0
pip install scikit-learn==1.3.0
pip install pillow==10.0.0
```

## Autores

-   Everaldo Cristiano Reis Júnior
-   Gabriel Neves da Mata
-   Tiago Lima de Souza

## Trabalhos Futuros

-   Expandir para 5+ classes (papel, plástico, vidro, metal, orgânico)
-   Testar arquiteturas mais avançadas (EfficientNet, ResNet)
-   Desenvolver separador automático embarcado com mecanismo de classificação em tempo real
-   Otimizar para edge computing e dispositivos IoT
