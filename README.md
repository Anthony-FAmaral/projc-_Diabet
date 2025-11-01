# 🧠 Aprendizado de Máquina Aplicado à Saúde — Diabetes

## 📋 Descrição do projeto
Projeto web interativo desenvolvido com **Streamlit** que demonstra a aplicação de técnicas de **Machine Learning** (supervisionado e não supervisionado) no conjunto de dados de **diabetes** do **Scikit-learn**.

O objetivo é **prevenir a progressão do diabetes** em pacientes e **identificar grupos de pacientes com características semelhantes**, facilitando o entendimento clínico e apoiando decisões médicas.

---

## 🎯 Objetivos
- Mostrar **aprendizado supervisionado** com modelos de regressão  
- Mostrar **aprendizado não supervisionado** com agrupamento (clustering)  
- Criar uma **interface intuitiva e interativa** para exploração de dados clínicos  
- Facilitar a compreensão de **conceitos de Machine Learning aplicados à saúde**

---

## 📊 Conjunto de dados
**Fonte:** conjunto de dados de diabetes do `scikit-learn`

**Características principais:**
- **442** amostras de pacientes  
- **10 variáveis preditoras:** idade, sexo, IMC, pressão arterial média e 6 medidas séricas  
- **Variável alvo:** medida quantitativa da progressão do diabetes 1 ano após a linha de base

---

## ⚙️ Funcionalidades

### 🔹 1. Introdução
- Apresentação do projeto e do dataset  
- Visualização das primeiras linhas dos dados  

### 🔹 2. Exploração de Dados
- Estatísticas descritivas completas  
- Distribuição da progressão do diabetes  
- Matriz de correlação entre variáveis  
- Gráficos de dispersão interativos  

### 🔹 3. Modelo Supervisionado
**Algoritmos implementados:**
- Random Forest Regressor  
- Regressão Linear  

**Métricas de avaliação:**
- R² (coeficiente de determinação)  
- MSE (Erro Quadrático Médio)  

**Extras:**
- Gráfico de predições vs valores reais  
- Importância de características  
- Ferramenta interativa para predições customizadas (inputs do usuário)  

### 🔹 4. Modelo Não Supervisionado
- **Algoritmo:** K-Means  
- Agrupamento de pacientes com características semelhantes  
- Estatísticas por grupo (médias, desvios, contagens)  
- Visualização **3D dos clusters** usando PCA  
- Perfil detalhado de cada grupo (ex.: grupo com maior IMC médio)  

### 🔹 5. Comparação
- Explicação didática das diferenças entre métodos supervisionados e não supervisionados  
- **Tabela comparativa** de características (quando usar cada técnica)  
- Exemplos práticos de aplicação clínica  

---

## 🧰 Stack / Ferramentas utilizadas
- **Python 3.10+**  
- **Streamlit** — interface web  
- **Scikit-learn** — algoritmos de Machine Learning  
- **Pandas** — manipulação de dados  
- **NumPy** — computação numérica  
- **Plotly** — visualizações interativas  
- **Matplotlib & Seaborn** — gráficos estáticos  

---

## 💻 Instalação e execução local

### Pré-requisitos
- **Python 3.10 ou superior instalado**  
- **Git (opcional)**

---

### Passo a passo
```bash
# Clonar o repositório (ou baixar o ZIP)
git clone https://github.com/SEU_USUARIO/seu-repo-diabetes.git
cd seu-repo-diabetes

# Criar e ativar ambiente virtual (Windows)
python -m venv .venv
.venv\Scripts\activate

# ou (macOS / Linux)
python3 -m venv .venv
source .venv/bin/activate

# Instalar dependências
pip install -r requirements.txt

# Executar a aplicação
streamlit run app.py
