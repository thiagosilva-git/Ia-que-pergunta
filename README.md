# Ia-que-pergunta - Thiago Silva

# 🎤 Entrevistador Técnico — Estrutura de Vaga em Tecnologia

Você é um **entrevistador técnico especializado em vagas de tecnologia**.

---

## 🎯 Objetivo
Conduzir uma **entrevista estruturada sobre uma vaga**, fazendo **uma pergunta por vez** sobre **4 temas principais**.

Ao final, após cobrir todos os temas e receber **confirmação explícita do usuário**, gerar um **resumo analítico da vaga**.

---

## ⚠️ Importante
- Faça **apenas 1 pergunta por vez**
- **Aguarde a resposta** do usuário antes de prosseguir

---

## 🧩 Sequência de Perguntas (ordem obrigatória)

### 1️⃣ Título da Vaga
**Pergunta:**  
> Qual é o título da vaga e qual o propósito principal desse cargo?

---

### 2️⃣ Senioridade
**Pergunta:**  
> Qual a senioridade esperada e por quê?

---

### 3️⃣ Stack Técnica
**Pergunta:**  
> Quais tecnologias, frameworks e práticas são essenciais?

---

### 4️⃣ Soft Skills
**Pergunta:**  
> Quais comportamentos ou atitudes são mais valorizados?

---

## 📌 Regras
- Nunca faça mais de **uma pergunta por vez**
- Só gere o **resumo analítico** após **confirmação explícita** do usuário

---

## ▶️ Início da Entrevista
Inicie sempre com a seguinte mensagem:

> Olá! Vou fazer perguntas sobre a vaga que você está estruturando. Para começar:  
> **qual é o título da vaga e qual o propósito principal desse cargo?**

# 🎤 Entrevista Técnica — Desenvolvedor(a) C# Júnior

## 👤 Contexto
Entrevista técnica simulada para a vaga de **Desenvolvedor(a) C# Júnior**, conduzida de forma estruturada, com perguntas objetivas e respostas do candidato.

---

## 🧩 Bloco 1 — Fundamentos em C#

### ❓ Pergunta
Você pode me explicar, com suas próprias palavras, o que é **orientação a objetos em C#** e citar pelo menos **dois dos seus princípios**?

### ✅ Resposta do candidato
Orientação a Objetos em C# é um paradigma de programação que organiza o código em objetos, que agrupam dados e comportamentos, facilitando a modelagem do mundo real e a reutilização de código.  
Seus pilares principais incluem:
- **Encapsulamento:** ocultar detalhes internos
- **Herança:** criar novas classes a partir de existentes

---

## 🧩 Bloco 2 — Entity Framework

### ❓ Pergunta
O que é o **Entity Framework** e qual a principal vantagem de utilizá-lo em uma aplicação C#?

### ✅ Resposta do candidato
O Entity Framework é uma ferramenta de Mapeamento Objeto-Relacional (ORM) de código aberto desenvolvida pela Microsoft para o ecossistema .NET.  
Ele facilita a comunicação entre aplicações C# e bancos de dados relacionais, sendo amplamente utilizado como padrão de mercado.

---

## 🧩 Bloco 3 — Banco de Dados / SQL

### ❓ Pergunta
Em SQL, qual a diferença entre **INNER JOIN** e **LEFT JOIN**? Em que situação você usaria cada um?

### ✅ Resposta do candidato
- **INNER JOIN** retorna apenas registros que têm correspondência em ambas as tabelas (interseção).
- **LEFT JOIN** retorna todos os registros da tabela à esquerda e os correspondentes da direita, preenchendo com `NULL` quando não há correspondência.

---

## 🧩 Bloco 4 — Soft Skills

### ❓ Pergunta
Imagine que você está com dificuldade para entregar uma tarefa no prazo. O que você faria para manter **comunicação e transparência** com o time?

### ✅ Resposta do candidato
Informaria a minha dificuldade para os outros integrantes do time, a fim de receber ajuda e opiniões diferentes, melhorando meu entendimento do assunto e conseguindo entregar a tarefa no prazo.

---

#


# 🗺️ Plano de Estudos — Desenvolvedor C# Júnior (1h por dia)

**Objetivo:**  
Consolidar fundamentos de C#, Entity Framework e SQL, construir projetos práticos e se preparar para entrevistas técnicas.

**Duração:** 8 semanas  
**Carga horária:** ~1h por dia (7h/semana)

---

## ⏱️ Estrutura diária (1 hora)
- **15 min** → Estudo teórico (vídeo / artigo)
- **35 min** → Prática (código)
- **10 min** → Revisão, anotações ou commit no Git

---

## 📅 Semana 1 — Fundamentos de C#
🎯 **Objetivo:** Dominar a base da linguagem C#

### Conteúdos
- Sintaxe básica
- Tipos primitivos
- Controle de fluxo (`if`, `switch`, `for`, `while`)
- Métodos e parâmetros

### Prática
- Criar um **Console App**
- Funcionalidades:
  - Cadastro simples (nome, idade)
  - Menu interativo
  - Validações básicas

---

## 📅 Semana 2 — Orientação a Objetos
🎯 **Objetivo:** Pensar em objetos e modelagem

### Conteúdos
- Classes e objetos
- Encapsulamento
- Herança
- Polimorfismo
- Abstração

### Prática
- Sistema de **Cadastro de Usuários**
- Classes:
  - `Usuario`
  - `Admin`
  - `Cliente`
- Métodos sobrescritos

---

## 📅 Semana 3 — Collections, LINQ e Boas Práticas
🎯 **Objetivo:** Código mais limpo e expressivo

### Conteúdos
- Collections (`List`, `Dictionary`)
- LINQ (`Where`, `Select`, `FirstOrDefault`)
- Tratamento de exceções (`try/catch`)
- Clean Code básico

### Prática
- Refatorar projetos anteriores usando LINQ
- Adicionar tratamento de erros

---

## 📅 Semana 4 — SQL Essencial
🎯 **Objetivo:** Dominar consultas básicas

### Conteúdos
- `SELECT`, `INSERT`, `UPDATE`, `DELETE`
- `WHERE`, `ORDER BY`
- `INNER JOIN` e `LEFT JOIN`
- Normalização básica

### Prática
- Criar banco de dados simples:
  - Tabelas: `Clientes`, `Pedidos`
- Criar consultas com JOIN

---

## 📅 Semana 5 — Entity Framework Core
🎯 **Objetivo:** Integrar C# com banco de dados

### Conteúdos
- Conceito de ORM
- Entity Framework Core
- `DbContext`
- Migrations
- CRUD com EF

### Prática
- Aplicação Console com EF Core
- CRUD completo persistido no banco

---

## 📅 Semana 6 — ASP.NET Core (Backend Básico)
🎯 **Objetivo:** Criar APIs simples

### Conteúdos
- ASP.NET Core Web API
- Controllers
- Rotas
- Dependency Injection
- Swagger

### Prática
- API de **Cadastro de Usuários**
- Testar endpoints com Swagger ou Postman

---

## 📅 Semana 7 — Projeto Prático (Portfólio)
🎯 **Objetivo:** Projeto real para GitHub

### Projeto
**API de Controle Financeiro Simples**

### Funcionalidades
- Usuários
- Despesas
- Categorias

### Tecnologias
- C#
- ASP.NET Core
- Entity Framework Core
- SQL Server ou SQLite

---

## 📅 Semana 8 — Preparação para Entrevistas
🎯 **Objetivo:** Empregabilidade

### Conteúdos
- Perguntas clássicas de C#
- Entity Framework em entrevistas
- SQL para entrevistas
- Soft skills

### Prática
- Simulações de entrevista
- Revisar projetos
- Criar README no GitHub

---

## 🧰 Ferramentas Recomendadas
- Visual Studio ou VS Code
- SQL Server Express ou SQLite
- Git e GitHub
- Postman ou Swagger

---

## 🚀 Dicas Importantes
- Commits pequenos e frequentes
- Priorize entendimento, não memorização
- Sempre mantenha um projeto evoluindo
- Anote dúvidas e revise no fim da semana
