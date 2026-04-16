# Guia Completo de Python

Um guia detalhado sobre os conceitos fundamentais da linguagem Python para iniciantes.

## Índice
1. [O que é Python?](#1-o-que-é-python)
2. [Variáveis](#2-variáveis)
3. [Entrada e Saída](#3-entrada-e-saída)
4. [Listas e Estruturas de Dados](#4-listas-e-estruturas-de-dados)
5. [Condições, Repetições e Operações](#5-condições-repetições-e-operações)
6. [Funções](#6-funções)
7. [Persistência](#7-persistência)

---

## 1. O que é Python?

Python é uma linguagem de programação de alto nível, interpretada e orientada a objetos. Ela é conhecida pela sua sintaxe simples e legível, tornando-a ideal para iniciantes e profissionais.

**Características principais:**
- Sintaxe clara e fácil de aprender
- Tipagem dinâmica
- Interpretada (não precisa compilação)
- Multiplataforma
- Grande comunidade e bibliotecas

---

## 2. Variáveis

Variáveis são espaços na memória que armazenam valores. Python suporta vários tipos de dados.

### Melhores Práticas para Nomes de Variáveis

- Use nomes descritivos e em minúsculas
- Separe palavras com underscore (_)
- Evite uma única letra (exceto em loops)
- Não use palavras reservadas do Python

```
# ✓ Bom
idade_usuario = 25
nome_completo = "Alex Mazur"
quantidade_macas = 10

# ✗ Ruim
i = 25
n = "Alex Mazur"
x = 10
```
### Tipos de Dados Primitivos

```
# String (texto)
nome = "Alex Mazur"
print(type(nome))  # <class 'str'>

# Inteiro (int)
idade = 25
print(type(idade))  # <class 'int'>

# Racional/Flutuante (float)
altura = 1.75
print(type(altura))  # <class 'float'>

# Booleano (bool)
ativo = True
disponivel = False
print(type(ativo))  # <class 'bool'>
```
## 3.  Entrada e Saída

### Entrada de Dados - input()
A função input() permite que o usuário insira dados pelo teclado.
```
# Receber entrada do usuário
nome = input("Qual é o seu nome? ")
print(f"Olá, {nome}!")
# Entrada de números (converter para int ou float)
numero = int(input("Informe um número: "))
nota = float(input("Informe sua nota: "))
```

### Exibição de Dados - print()
A função print() exibe mensagens e valores no console.
```
# Print simples
print("Olá, mundo!")

# Print com múltiplos valores
print("Nome:", "Alex", "Idade:", 25)

# Print com formatação (f-string)
idade = 25
print(f"Tenho {idade} anos")

# Print com quebra de linha
print("Linha 1")
print("Linha 2")
```
## 4. Listas e Estruturas de Dados
### Listas - list
Listas são coleções ordenadas e mutáveis (podem ser modificadas).
```
# Criar uma lista
frutas = ["maçã", "uva", "laranja"]

# Acessar elementos (índice começa em 0)
print(frutas[0])   # maçã
print(frutas[-1])  # laranja (último elemento)

# Adicionar elementos
frutas.append("morango")
frutas.insert(1, "banana")  # inserir em posição específica

# Remover elementos
frutas.remove("uva")        # remover por valor
frutas.pop(0)               # remover por índice

# Fazer buscas
print("maçã" in frutas)     # True
print(len(frutas))          # comprimento da lista

# Iterar sobre a lista
for fruta in frutas:
    print(fruta)

```
### Tuplas - tuple
Tuplas são coleções ordenadas e imutáveis (não podem ser modificadas).

```
# Criar uma tupla
frutas_quantidade = (["maçã", "uva"], [5, 3])

# Acessar elementos
print(frutas_quantidade[0])  # ['maçã', 'uva']

# Tuplas são imutáveis - não podem ser modificadas após criação
# frutas_quantidade[0] = "banana"  # Erro!
```

### Dicionários - dict
Dicionários armazenam pares chave-valor e são muito úteis para organizar dados.
```
# Criação
frutas = {'maca': 10, 'banana': 5}

# Acesso
print(frutas['maca']) # 10

# Atualização/Inserção
frutas['maca'] = 15
frutas['laranja'] = 8

# Iteração
for chave, valor in frutas.items():
    print(f"{chave}: {valor}")
```

## 5. Condições, Repetições e Operações
### Condições - if, elif, else
```
idade = 18

if idade >= 18:
    print("Maior de idade")
elif idade >= 13:
    print("Adolescente")
else:
    print("Criança")

# Operador ternário (condição em uma linha)
categoria = "Adulto" if idade >= 18 else "Menor"
print(categoria)
```

### Repetições - while
```
# Loop while (enquanto)
contador = 0
while contador < 5:
    print(contador)
    contador += 1

```
### Repetições - for
```
# Loop for (para cada)
for i in range(5):
    print(i)  # 0, 1, 2, 3, 4

# Iterar sobre uma lista
frutas = ["maçã", "uva", "laranja"]
for fruta in frutas:
    print(fruta)

```
### Operações Booleanas
```# AND (e)
if idade >= 18 and pode_dirigir:
    print("Pode dirigir")

# OR (ou)
if chovendo or muito_frio:
    print("Ficar em casa")

# NOT (não)
if not indisponivel:
    print("Disponível")


### Comparações
print(10 > 5)    # True
print(10 == 5)   # False
print(10 != 5)   # True
print(10 <= 10)  # True
print(10 >= 5)   # True
```

## 6. Funções
Funções são blocos de código reutilizáveis que executam uma tarefa específica.

### Funções Básicas
```
# Definir uma função
def saudacao(nome):
    return f"Olá, {nome}!"

# Chamar a função
mensagem = saudacao("Alex")
print(mensagem)  # Olá, Alex!

# Função com múltiplos parâmetros
def soma(a, b):
    return a + b

resultado = soma(5, 3)  # 8

### Métodos de String Úteis
texto = "Alex Mazur"

# Converter para minúsculas - lower()
print(texto.lower())  # alex mazur

# Converter para maiúsculas - upper()
print(texto.upper())  # ALEX MAZUR

# Primeira letra maiúscula - capitalize()
print(texto.capitalize())  # Alex mazur

# Dividir string - split()
palavras = texto.split(" ")  # ["Alex", "Mazur"]

# Substituir texto - replace()
novo_texto = texto.replace("Alex", "João")  # João Mazur
```
### Sequências - range()
A função range() gera uma sequência de números.
```
# range(inicio, fim, passo)
for i in range(1, 10):
    print(i)  # 1, 2, 3, 4, 5, 6, 7, 8, 9

# Com passo
for i in range(0, 10, 2):
    print(i)  # 0, 2, 4, 6, 8

# Converter para lista
numeros = list(range(5))  # [0, 1, 2, 3, 4]
```

## 7. Persistência
### JSON - Serialização e Desserialização de Dados
Salvar e carregar dados em formato JSON (JavaScript Object Notation).
```
import json

# Dados a serem salvos
dados = {
    "nome": "Alex",
    "idade": 25,
    "email": "alex@example.com"
}

# Salvar em arquivo JSON
with open("dados.json", "w", encoding="utf-8") as arquivo:
    json.dump(dados, arquivo, indent=4, ensure_ascii=False)

# Carregar de arquivo JSON
with open("dados.json", "r", encoding="utf-8") as arquivo:
    dados_carregados = json.load(arquivo)
    print(dados_carregados)


### Arquivos - Leitura e Escrita
Trabalhar com arquivos de texto para armazenar dados.

# Escrever em arquivo
with open("mensagem.txt", "w", encoding="utf-8") as arquivo:
    arquivo.write("Olá, mundo!")

# Ler arquivo completo
with open("mensagem.txt", "r", encoding="utf-8") as arquivo:
    conteudo = arquivo.read()
    print(conteudo)

# Ler linha por linha
with open("mensagem.txt", "r", encoding="utf-8") as arquivo:
    for linha in arquivo:
        print(linha.strip())  # strip() remove quebra de linha

```
### Banco de Dados - SQLite
Armazenamento persistente de dados estruturados.

```
import sqlite3

# Conectar ao banco de dados (cria se não existir)
conexao = sqlite3.connect("dados.db")
cursor = conexao.cursor()

# Criar tabela
cursor.execute("""
    CREATE TABLE IF NOT EXISTS usuarios (
        id INTEGER PRIMARY KEY,
        nome TEXT NOT NULL,
        email TEXT UNIQUE,
        idade INTEGER
    )
""")

# Inserir dados
cursor.execute("INSERT INTO usuarios (nome, email, idade) VALUES (?, ?, ?)",
               ("Alex Mazur", "alex@example.com", 25))

# Confirmar alterações
conexao.commit()

# Consultar dados
cursor.execute("SELECT * FROM usuarios")
usuarios = cursor.fetchall()
for usuario in usuarios:
    print(usuario)

# Fechar conexão
conexao.close()```
