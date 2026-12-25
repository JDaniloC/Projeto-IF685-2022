# Banco de dados com Oracle e MongoDB

> Projetos de banco de dados feitos em etapas, do minimundo às consultas, em Oracle e MongoDB.

<p align="center">
  <img alt="Diagrama EER dos centros de diagnósticos médicos" src="./clinicas.png" width="100%">
</p>

<p align="center">
  <img alt="Diagrama EER do aluguel de salas e lojas" src="./alugueis.png" width="80%">
</p>

## O que há no repositório

- Modelagem de dois domínios, centros de diagnósticos médicos e aluguel de salas e lojas, com minimundo, diagrama EER e normalização.
- Scripts Oracle para criar, povoar e consultar as tabelas, nas versões relacional e objeto-relacional.
- Blocos PL/SQL com pacote, funções, procedimentos, cursores e triggers.
- Scripts MongoDB de criação, povoamento e consulta sobre outros dois temas: estudantes e cursos; times, jogos e campeonatos.

## Como foi feito

- Sequência de trabalho: minimundo, esquema conceitual, esquema relacional, normalização, SQL, adaptação para objeto-relacional e, por fim, NoSQL.
- Oracle, com tipos de objeto, VARRAY e nested tables na versão objeto-relacional.
- MongoDB, com agregações, `$lookup`, busca textual e map-reduce.
- `docker-compose` para subir o MongoDB localmente.

## Contexto

Trabalho em grupo da disciplina IF685 (Gerenciamento de Dados e Informação), em 2022.

[Ver o código no GitHub](https://github.com/JDaniloC/Projeto-IF685-2022)
