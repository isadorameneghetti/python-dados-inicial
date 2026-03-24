# Python Dados - Minha Jornada em Ciência de Dados 📊

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow.svg)
![Curso](https://img.shields.io/badge/Curso-Python%20para%20Dados-orange)

## 📋 Sobre o Projeto

**Python Dados** é o terceiro passo na minha jornada de aprendizado rumo à Engenharia de Inteligência Artificial. Este repositório documenta minha evolução no curso **"Python: trabalhando com dados"**, onde aprendo a manipular, analisar e extrair insights de dados utilizando Python.

Agora que já dominei os fundamentos da linguagem e a orientação a objetos, é hora de mergulhar no mundo da **Ciência de Dados**!

## 🎯 Minha Trilha para Engenharia de IA

```
🚀 Python Básico (Sabor Express - Estrutural) ✅ Concluído
   ↓
🧠 Python: Orientação a Objetos (Sabor Express - POO) ✅ Concluído
   ↓
📊 Python: Trabalhando com Dados ⬅️ Você está aqui
   ↓
🤖 Fundamentos de Machine Learning
   ↓
🧬 Deep Learning & Redes Neurais
   ↓
⚡ Engenharia de IA (Objetivo Final)
```

## 📁 Estrutura do Projeto

```
python-dados-inicial/
│
├── aula01.ipynb          # 🎯 Fundamentos de Dados
├── aula02.ipynb          # 🎯 Estruturas de Dados
├── aula03.ipynb          # 🎯 Condicionais e Lógica
├── aula04.ipynb          # 🎯 Loops e Iterações
├── aula05.ipynb          # 🎯 Listas e Dicionários
│
└── README.md             # Documentação do projeto
```

## 📚 O que Aprendi em Cada Aula

### **aula01.ipynb** - Primeiros Passos com Dados
- **Conceitos:** print(), variáveis, tipos primitivos
- **Exercícios:** 5 exercícios práticos
- **Habilidade:** Entrada e saída básica de dados

### **aula02.ipynb** - Manipulação de Dados
- **Conceitos:** Strings, métodos de texto, input(), conversão de tipos
- **Exercícios:** 10 exercícios práticos
- **Habilidade:** Manipular textos e números, operações matemáticas

### **aula03.ipynb** - Lógica Condicional
- **Conceitos:** if/elif/else, operadores lógicos (and/or/not), comparações
- **Exercícios:** 13 exercícios práticos
- **Habilidade:** Tomada de decisão baseada em dados

### **aula04.ipynb** - Estruturas de Repetição
- **Conceitos:** while loops, for loops, range(), validação de dados
- **Exercícios:** 9 exercícios práticos
- **Habilidade:** Processamento de múltiplos dados, loops condicionais

### **aula05.ipynb** - Estruturas de Dados Avançadas
- **Conceitos:** Listas, fatiamento, métodos de lista, dicionários
- **Exercícios:** 10 exercícios práticos
- **Habilidade:** Organização e manipulação de coleções de dados

## 📊 Exercícios Práticos Realizados

### Aula 01
- Hello World!
- Impressão de números e textos
- Manipulação de variáveis
- Loop básico em strings

### Aula 02
- Operações matemáticas (+, -, *, /, //, %, **)
- Média de notas
- Cálculo de média ponderada
- Manipulação de strings (upper, lower, strip, replace)
- Validação de entrada de dados

### Aula 03
- Comparação de números
- Análise de crescimento (positivo/negativo)
- Identificação de vogais/consoantes
- Cálculo de maior/menor valor
- Ordenação de números
- Classificação de triângulos
- Cálculo de descontos por faixa
- Análise de variação percentual

### Aula 04
- Números entre intervalos
- Crescimento populacional (simulação)
- Validação de notas
- Média de temperaturas
- Cálculo de fatorial
- Tabuada
- Números primos
- Distribuição etária
- Sistema de votação

### Aula 05
- Média de gastos mensais
- Porcentagem de gastos acima do limite
- Inversão de listas
- Números primos
- Validação de datas
- Cálculo de crescimento bacteriano
- Classificação de produtos (doce/amargo)
- Correção de prova
- Análise de temperaturas mensais

## 🧠 Conexão com Ciência de Dados e IA

Cada conceito aprendido aqui é fundamental para a jornada em IA:

| Conceito | Aplicação em Ciência de Dados |
|----------|-------------------------------|
| **Variáveis** | Armazenamento de features |
| **Listas** | Coleções de dados, arrays |
| **Dicionários** | Dados estruturados (JSON-like) |
| **Condicionais** | Filtragem de dados |
| **Loops** | Processamento em lote |
| **Métodos de string** | Limpeza de dados textuais |
| **Operações matemáticas** | Cálculo de métricas, normalização |
| **Validação** | Data quality, outliers |

## 📈 Exemplos de Análises Realizadas

### Análise de Gastos (Aula 05)
```python
gastos = [2172.54, 3701.35, 3518.09, 3456.61, 3249.38, 2840.82, 3891.45, 3075.26, 2317.64, 3219.08]
media = sum(gastos) / len(gastos)
acima_3000 = sum(1 for g in gastos if g > 3000)
# Resultado: 70% dos gastos acima de R$3000, média de R$3144
```

### Análise de Temperaturas (Aula 05)
```python
temperaturas = [23, 22, 12, 13, 18, 20, 21, 22, 23, 18, 24, 12]
media_anual = sum(temperaturas) / 12
meses_acima_media = [meses[i] for i, t in enumerate(temperaturas) if t > media_anual]
# Identificando meses mais quentes que a média
```

### Validação de Data (Aula 05)
```python
# Verificação de ano bissexto e dias por mês
if (ano % 4 == 0 and ano % 100 != 0) or (ano % 400 == 0):
    dias_fevereiro = 29
else:
    dias_fevereiro = 28
```

## 🚀 Como Executar

1. **Pré-requisito:** Python 3.x instalado com Jupyter Notebook/Colab
2. **Abra os notebooks:**
   ```bash
   # No Google Colab
   # Faça upload dos arquivos .ipynb
   
   # Ou localmente
   jupyter notebook aula01.ipynb
   ```

## 📊 Estatísticas do Projeto

- **Total de aulas:** 5
- **Total de exercícios:** 47
- **Conceitos aprendidos:** 20+
- **Linhas de código:** 500+
- **Tipos de análise:** 10+ (financeira, climática, populacional, etc.)

## 🔮 Próximos Passos na Trilha de Dados

Com esta base, estou pronto para:

1. **Bibliotecas Científicas**
   - NumPy para arrays multidimensionais
   - Pandas para DataFrames
   - Matplotlib/Seaborn para visualização

2. **Análise de Dados Real**
   - Carregar datasets reais
   - Limpeza e pré-processamento
   - Análise exploratória

3. **Estatística para Dados**
   - Distribuições
   - Correlações
   - Testes de hipótese

## 💭 Reflexão

> "Cada número que processei, cada lista que percorri, cada validação que implementei, foi um passo em direção à análise de dados real. Se o Sabor Express me ensinou a programar, e a POO me ensinou a organizar, agora estou aprendendo a **entender os dados**. E dados são a matéria-prima da Inteligência Artificial."

---

**Desenvolvido com dedicação durante o curso "Python: trabalhando com dados" da Alura** 🐍

*"Dados são o novo petróleo, e Python é minha ferramenta de refino."*