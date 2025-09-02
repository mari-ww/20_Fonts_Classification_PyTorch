# 20 Fonts Classification with PyTorch

Este projeto apresenta o **treinamento de um modelo de classificação de imagens** utilizando o dataset [20 Fonts Classification](https://www.kaggle.com/datasets/samoilovmikhail/20-fonts-classification) do Kaggle.

## Objetivo

- Treinar um modelo supervisionado de classificação de imagens para reconhecer letras em 20 fontes diferentes
- Aplicar técnicas de **pré-processamento e normalização** de imagens
- Avaliar métricas de desempenho do modelo (accuracy, loss, confusion matrix)
- Preparar base para projetos futuros de classificação e reconhecimento de padrões visuais

## Tecnologias Utilizadas

- Python
- PyTorch
- Pandas
- Matplotlib / Seaborn (visualização)
- NumPy

## Conteúdo do Repositório

- `Font_Classification_PyTorch.ipynb` : Notebook com o processo completo de pré-processamento, treinamento e avaliação do modelo
- `README.md` : Documentação do projeto

## Principais Etapas

- Pré-processamento das imagens (redimensionamento, normalização)
- Criação do dataset e dataloaders no PyTorch
- Definição e treinamento do modelo de rede neural
- Avaliação do modelo e visualização dos resultados
- Discussão sobre acurácia e possíveis melhorias

## Como Executar

1. Clonar o repositório
```bash
git clone https://github.com/mari-ww/20_Fonts_Classification_PyTorch.git
```

2. Abrir o notebook Font_Classification_PyTorch.ipynb no Jupyter Notebook ou Google Colab.

3. Instalar as dependências (se necessário):
```bash
pip install torch torchvision pandas matplotlib seaborn numpy
```

## Links Úteis
Dataset original: [20 Fonts Classification - Kaggle](https://www.kaggle.com/datasets/samoilovmikhail/20-fonts-classification)
