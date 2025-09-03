# dio-desafio-projeto-bootcamp-baires-modulo5-fundamentos-e-praticas-deep-learning
Desafio de Projeto - Baires Detecção de Classes
# Projeto YOLO - Detecção de Objetos com Transfer Learning

Este projeto faz parte do **Bootcamp BairesDev - Módulo 5** e tem como objetivo aplicar **transfer learning com a rede YOLOv8** para treinar um modelo de detecção de objetos.  

O trabalho consistiu em **retreinar a rede YOLO** adicionando duas novas classes personalizadas — **celular** e **capacete** — além das já existentes no dataset **COCO**, utilizando também um **dataset adicional criado e rotulado no Roboflow**.

---

## 📚 Objetivos
- Configurar o ambiente no **Google Colab** para rodar a rede YOLOv8.  
- Utilizar o **dataset COCO** (pré-rotulado) como base.  
- Criar e rotular um **dataset próprio no Roboflow** com **38 imagens**, contendo as classes **celular** e **capacete**.  
- Treinar e validar a rede.  
- Realizar testes práticos com imagens externas e verificar a acurácia do modelo.

---

## 🛠️ Tecnologias Utilizadas
- [Python 3](https://www.python.org/)  
- [Google Colab](https://colab.research.google.com/)  
- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)  
- [Roboflow](https://roboflow.com/) (rotulação e augmentação do dataset adicional)  
- [Torch](https://pytorch.org/)  

---

## ⚙️ Estrutura do Projeto
O projeto é desenvolvido em um **google colab" (`dio-desafio-projeto-bootcamp-baires-modulo5.ipynb`) e dividido nas seguintes etapas principais:

1. **Configuração do ambiente**  
   - Instalação do YOLOv8 e bibliotecas auxiliares.  
   - Configuração da API do Roboflow.  

2. **Definição dos Datasets**  
   - Dataset **personalizado com 38 imagens rotuladas no Roboflow**, contendo **celular** e **capacete**.  
   - Unificação das classes em um arquivo `data.yaml`.  

3. **Treinamento da rede**  
   - Aplicação de transfer learning sobre pesos pré-treinados.  
   - Salvamento do modelo treinado em `/runs/detect/train/weights/best.pt`.  

4. **Testes e Avaliação**  
   - Execução de inferências em imagens de teste.  
   - Comparação de resultados para validar a inclusão das novas classes.  

📊 Resultados Obtidos
O modelo YOLOv8 foi treinado com sucesso utilizando transfer learning.

Fonte de dados:

Dataset personalizado com 38 imagens rotuladas no Roboflow.

As classes celular e capacete foram incorporadas ao modelo e detectadas com sucesso.

Exemplos de predição mostram a rede detectando corretamente os objetos em imagens externas.

Exemplo de saída (detecção após treinamento):



