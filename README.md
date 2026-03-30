# Explorando IA Generativa em um Pipeline de ETL com Python 🚀

Este projeto faz parte de um desafio de código da **DIO (Digital Innovation One)**, focado em consolidar conhecimentos de **Engenharia de Dados** e **Inteligência Artificial**. O objetivo é criar um pipeline ETL (Extract, Transform, Load) que utiliza IA Generativa para personalizar a comunicação com clientes/usuários.

## 📋 Objetivo do Desafio
Reimaginar ou replicar um fluxo de dados onde:
1. **Extraímos** IDs de usuários de uma planilha ou API.
2. **Transformamos** esses dados brutos, utilizando a API da OpenAI (GPT) para gerar mensagens ou insights personalizados.
3. **Carregamos** as informações transformadas de volta para uma API ou um novo arquivo de saída.

---

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Python 3.x
* **Manipulação de Dados:** Pandas
* **Integração de APIs:** Requests
* **IA Generativa:** OpenAI API (GPT-4 / GPT-3.5)
* **Ambiente:** Google Colab ou VS Code

---

## 🔄 Etapas do Pipeline (ETL)

### 1. Extração (Extract)
Nesta fase, o script lê uma lista de IDs de usuários a partir de um arquivo CSV (`SDW2023.csv`) e consome uma API REST para obter os detalhes de cada perfil (nome, conta, saldo, etc.).

```python
import pandas as pd

# Lendo os IDs do arquivo CSV
df = pd.read_csv('SDW2023.csv')
user_ids = df['UserID'].tolist()
