# AI

Built-in AI functions - text-to-SQL, result summaries, chat, embeddings, semantic search.

## When to use

The user asks in natural language and you want the server's own model to write or run the SQL, summarize a result, answer a question, or embed a text. When you can write the SQL yourself, do that instead: it is faster and exact.

## Recipes

Get the SQL for a question without running it (one value):

```sql
SELECT ai_showsql('total amount per region in sales.orders');
```

Run the question and get the rows:

```sql
SELECT * FROM ai_sql('total amount per region in sales.orders');
```

Get the answer as a sentence (generates the SQL, runs it, then summarizes):

```sql
SELECT ai_narrate('total amount per region in sales.orders');
```

Ask the chat model:

```sql
SELECT answer FROM ai_chat('Explain a window function in two sentences.');
```

Embed a text. The embedding column is a long text ('[0.01,-0.02,...]'); select dimensions alone when the size is all you need:

```sql
SELECT dimensions FROM ai_embed('hello world');
```

Search a vector table by meaning, in SQL. The table name is bare, without a schema:

```sql
SELECT content, source, score FROM ai_ragsearch('how long is the refund window', 5, 'docs');
```

## Pitfalls

- These functions are not listed in the engine's function catalog. They can still be called; do not look for them there.
- Keep the call forms shown above. ai_sql, ai_chat, ai_embed and ai_ragsearch return columns and go in FROM; in the SELECT list they are rejected with a message that shows the right form. ai_showsql and ai_narrate return one value.
- Use them in SELECT statements only. Inside any other statement (INSERT, EXPLAIN) they are rejected: run the function on its own and use its result in a second statement.
- An error that says a model or client "is not configured" means the administrator has not set up that model. Do not retry; tell the user.
- Every call reaches a language model and takes seconds. The query timeout of the server applies.
- Text-to-SQL is built for ordinary tables. For vector tables write the SQL yourself (topic vector).

## Next

- [vector](vector.md)
- [overview](overview.md)
