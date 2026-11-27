# Dados para uma Plataforma de Jogos Online

Projeto da disciplina **Banco de Dados Não Relacional** (FATEC Osasco), orientado pelo Prof. Vander Ribeiro Elme.

**Autor:** Caique Silva Rocha Cruz

## Sobre o projeto

Proposta de arquitetura de dados para uma plataforma de jogos online que precisa suportar o pico de lançamento de uma temporada e, ao mesmo tempo, gerar inteligência de negócio a partir do histórico de partidas.

## O que o projeto aborda

| Etapa | Tema | Decisão principal |
|---|---|---|
| 1 | Armazenamento e modelos NoSQL | Documentos (MongoDB) para perfis e itens, chave-valor (Redis) para estado de partidas, grafos (Neo4j) para amizades e equipes, colunas (Cassandra) para telemetria |
| 2 | Escalabilidade e Teorema CAP | AP para estado de partida e catálogo, CP para inventário e moeda virtual |
| 3 | Data Warehouse e mineração | Esquema estrela sobre participações em partidas, clustering para perfis de jogadores e regras de associação para itens usados em conjunto |
| 4 | Segurança e LGPD | Plano de hardening e direito ao esquecimento com pseudonimização no Data Warehouse |

## Arquivos

- `Relatório Técnico – Plataforma de Jogos Online.pdf`: relatório técnico completo, com justificativas, modelos JSON, esquema do DW, mineração e segurança.
- `Dados para uma Plataforma de Jogos Online.pdf`: slides da apresentação de 5 minutos.

## Tecnologias de referência

MongoDB · Redis · Neo4j · Apache Cassandra · Kafka · Data Warehouse colunar (ClickHouse, BigQuery ou Redshift)

## Observação

Trabalho acadêmico, sem código executável. O cenário é hipotético.
