# Banco de Dados — Equipe Rusteze

Exercícios práticos da disciplina de Banco de Dados.

A partir de 30/11, os exercícios constroem, etapa por etapa, a modelagem de dados do pré-projeto da equipe: o **SPA Express Cambucás**, um sistema de agendamento para spa com perfis, profissionais, serviços, agendamentos, pagamentos e notificações.

## Exercícios

| Data | Exercício | O que foi pedido |
|---|---|---|
| 23/11 | [Modelos Árvore e Relacional](2026-11-23_modelos-arvore-e-relacional) | Criar dois diagramas com nome, matrícula, bairro e cidade de alunos, usando dois dos quatro modelos vistos em aula, e um `.sql` com a estrutura de cada um. A equipe usou os modelos Árvore e Relacional. |
| 30/11 | [Modelo Conceitual (MCD)](2026-11-30_modelo-conceitual-mcd) | Elaborar o modelo conceitual de dados do pré-projeto. |
| 07/12 | [Modelo Entidade-Relacionamento (MER)](2026-12-07_modelo-entidade-relacionamento-mer) | Elaborar o MER a partir do MCD. |
| 14/12 | [Modelos Lógico e Físico (MLD e MFD)](2026-12-14_modelos-logico-e-fisico-mld-mfd) | Elaborar o modelo lógico e o modelo físico de dados a partir do MER. |

O enunciado de cada exercício está no `README.txt` da pasta.

## Modelagem do SPA Express Cambucás

Cada etapa parte da anterior:

1. **MCD:** entidades e relacionamentos do negócio, sem detalhes técnicos.
2. **MER:** o MCD detalhado em notação de Chen, com todos os atributos e a cardinalidade (mínimo, máximo) de cada relacionamento.
3. **MLD:** as entidades viram tabelas com chave primária, e os relacionamentos muitos-para-muitos ganham tabelas associativas.
4. **MFD:** as tabelas com os nomes e tipos de dados do PostgreSQL (`uuid`, `timestamptz`, `jsonb`...), além de chaves estrangeiras e campos únicos.

## Organização do repositório

- Uma pasta por aula, no formato `AAAA-MM-DD_assunto`. Com o ano na frente, as pastas aparecem em ordem cronológica.
- Nomes de pastas sem espaços e sem acentos.
- Cada pasta tem um `README.txt` com o que o professor pediu, junto com os arquivos entregues: os diagramas em imagem e, quando pedido, o `.sql`.

