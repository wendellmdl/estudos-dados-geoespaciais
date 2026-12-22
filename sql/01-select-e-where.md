# SQL — SELECT e WHERE

Registro das lições 1 e 2 do SQLBolt, feitas em 17/12/2026 (semana zero).
Os exemplos usam uma tabela imaginária de bairros, só para traduzir a sintaxe para o meu contexto.

## Lição 1 — SELECT queries 101

Uma consulta diz quais colunas quero, de qual tabela:

    SELECT nome, populacao
    FROM bairros;

- Cada linha é um registro (um bairro); cada coluna é uma propriedade dele.
- SELECT * traz todas as colunas: útil para inspecionar uma tabela nova, mas no dia a dia é melhor pedir só as colunas necessárias.

## Lição 2 — Queries with constraints (parte 1)

O WHERE filtra as linhas:

    SELECT nome, populacao
    FROM bairros
    WHERE populacao > 50000;

Operadores que já conheço:
- = igual a; != diferente de
- <, <=, >, >= comparações numéricas
- BETWEEN ... AND ... dentro de um intervalo, incluindo as pontas
- NOT BETWEEN fora do intervalo
- IN (...) igual a algum valor da lista
- NOT IN (...) diferente de todos os valores da lista

## Como isso vai aparecer nos meus projetos

- Projeto 1 (onde morar em Recife): filtrar bairros por faixa de população, zona ou renda é um WHERE com BETWEEN e IN.
- A pergunta vem primeiro; a sintaxe só traduz a pergunta.

## Próximo passo

- SQLBolt, Lesson 3 (constraints, parte 2).
