# 🐍 Introdução à Lógica de Programação com Python

Bem-vindo! Este guia é uma introdução simples e prática à lógica de programação usando a linguagem Python. Ideal para quem está começando do zero.

---

## 💡 O que é Lógica de Programação?

Lógica de programação é a habilidade de pensar de forma estruturada para resolver problemas com o computador. É como dar **instruções passo a passo** que o computador consegue entender e executar.

---

## 🐍 Por que aprender Python?

Python é uma das linguagens de programação mais populares do mundo. Ela é:

- ✅ Fácil de aprender
- ✅ Usada em várias áreas (web, automação, ciência de dados, inteligência artificial, etc.)
- ✅ Muito bem documentada e com uma comunidade ativa

---

## 📘 Conceitos Básicos

### 1. Entrada de Dados

```python
nome = input("Digite seu nome: ")
print("Olá,", nome)
```

---

### 2. Tipos de Dados

- `int` – número inteiro (ex: `5`)
- `float` – número decimal (ex: `3.14`)
- `str` – texto (ex: `"Olá"`)
- `bool` – booleano (ex: `True` ou `False`)

---

### 3. Operadores

```python
a = 10
b = 3

soma = a + b       # 13
sub = a - b        # 7
mult = a * b       # 30
div = a / b        # 3.33...
resto = a % b      # 1
```

---

### 4. Estrutura Condicional (`if`, `else`)

```python
idade = int(input("Digite sua idade: "))

if idade >= 18:
    print("Você é maior de idade.")
else:
    print("Você é menor de idade.")
```

---

### 5. Estrutura de Repetição

```python
for i in range(5):
    print("Repetição número", i)
```

---

## ✅ Exemplo Completo: Soma de Dois Números

```python
a = int(input("Digite o primeiro número: "))
b = int(input("Digite o segundo número: "))
soma = a + b
print("A soma é:", soma)
```

---

## 🧪 Exercícios Práticos

### 1. Par ou Ímpar

```python
numero = int(input("Digite um número: "))
if numero % 2 == 0:
    print(numero, "é par.")
else:
    print(numero, "é ímpar.")
```

---

### 2. Verificar se o número é positivo, negativo ou zero

```python
num = float(input("Digite um número: "))
if num > 0:
    print("Número positivo")
elif num < 0:
    print("Número negativo")
else:
    print("Zero")
```

---

### 3. Verificador de Número Primo (intermediário)

```python
numero = int(input("Digite um número: "))
if numero > 1:
    for i in range(2, numero):
        if numero % i == 0:
            print(numero, "não é primo.")
            break
    else:
        print(numero, "é primo.")
else:
    print("Números menores ou iguais a 1 não são primos.")
```

---

### 4. Contador com `while`

```python
contador = 1
while contador <= 5:
    print("Contando:", contador)
    contador += 1
```

---

### 5. Calculadora Simples

```python
a = float(input("Digite o primeiro número: "))
b = float(input("Digite o segundo número: "))
operador = input("Escolha a operação (+, -, *, /): ")

if operador == "+":
    print("Resultado:", a + b)
elif operador == "-":
    print("Resultado:", a - b)
elif operador == "*":
    print("Resultado:", a * b)
elif operador == "/":
    if b != 0:
        print("Resultado:", a / b)
    else:
        print("Erro: divisão por zero.")
else:
    print("Operador inválido.")
```

---

## 🎯 Próximos Passos

Depois de dominar o básico, você pode aprender:
- Listas e laços mais avançados
- Funções personalizadas
- Trabalhar com arquivos
- Módulos e bibliotecas
- Projetos práticos (calculadoras, jogos simples, bots, etc.)

---

**Bons estudos!** 🚀
