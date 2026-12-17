<img src="image/CoralSQL.jpeg" alt="banner" width="250">
# Fundamentos de Banco de Dados (SQL)

Esse arquivo reúne os comandos SQL mais usados no dia a dia, de forma direta e prática. A ideia aqui não é virar um curso avançado de banco de dados, mas garantir que você entenda o básico necessário pra acompanhar os ataques de SQL Injection.

## Índice
- [SELECT](#select)
- [WHERE](#where)
- [ORDER BY](#order-by)
- [LIMIT](#limit)
- [UNION](#union)
- [JOIN](#join)
- [GROUP BY](#group-by)
- [INSERT](#insert)
- [UPDATE](#update)
- [DELETE](#delete)

---

## SELECT

Comando usado pra **consultar** dados. É o comando mais básico e mais usado de todos.

```sql
SELECT nome, email FROM usuarios;
```

Isso retorna só as colunas `nome` e `email` da tabela `usuarios`. Se quiser todas as colunas de uma vez, usa o asterisco:

```sql
SELECT * FROM usuarios;
```

## WHERE

Serve pra **filtrar** os resultados, trazendo só as linhas que atendem a uma condição.

```sql
SELECT * FROM usuarios WHERE idade > 18;
```

Pode combinar várias condições com `AND` (e) e `OR` (ou):

```sql
SELECT * FROM usuarios WHERE idade > 18 AND cidade = 'Itajubá';
```

## ORDER BY

Ordena os resultados, de forma crescente (`ASC`, padrão) ou decrescente (`DESC`).

```sql
SELECT * FROM usuarios ORDER BY nome ASC;
SELECT * FROM usuarios ORDER BY idade DESC;
```

## LIMIT

Limita a quantidade de linhas retornadas. Muito usado pra paginação ou só pra testar uma query sem trazer a tabela inteira de uma vez.

```sql
SELECT * FROM usuarios LIMIT 10;
```

## UNION

Junta o resultado de **duas consultas diferentes** em uma única tabela de saída. Pra funcionar, as duas consultas precisam ter o mesmo número de colunas.

```sql
SELECT nome, email FROM clientes
UNION
SELECT nome, email FROM funcionarios;
```

> Esse comando é um dos mais usados em ataques de SQL Injection, já que permite "injetar" uma segunda consulta dentro de um campo vulnerável, combinando dados de uma tabela que o atacante não deveria ver com os dados legítimos da consulta original.

## JOIN

Enquanto o `UNION` empilha resultados, o `JOIN` **cruza dados entre tabelas diferentes** usando uma coluna em comum (geralmente uma chave estrangeira).

```sql
SELECT pedidos.id, usuarios.nome
FROM pedidos
JOIN usuarios ON pedidos.usuario_id = usuarios.id;
```

Isso junta a tabela `pedidos` com a tabela `usuarios`, trazendo o nome do usuário junto com o pedido dele.

## GROUP BY

Agrupa linhas que têm valores iguais em uma coluna, geralmente usado junto com funções de agregação como `COUNT`, `SUM`, `AVG`.

```sql
SELECT cidade, COUNT(*) FROM usuarios GROUP BY cidade;
```

Isso mostra quantos usuários existem em cada cidade.

## INSERT

Adiciona uma nova linha (registro) em uma tabela.

```sql
INSERT INTO usuarios (nome, email) VALUES ('Syler', 'syler@email.com');
```

## UPDATE

Altera dados já existentes.

```sql
UPDATE usuarios SET email = 'novo@email.com' WHERE id = 1;
```

> Cuidado: sem o `WHERE`, o `UPDATE` altera **todas** as linhas da tabela de uma vez.

## DELETE

Remove uma ou mais linhas.

```sql
DELETE FROM usuarios WHERE id = 1;
```

> Mesma regra do `UPDATE`: sem `WHERE`, apaga a tabela inteira.
