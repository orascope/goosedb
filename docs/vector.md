# Vector

Vector tables - similarity search, distance operators, keyword search, inserting embeddings.

## When to use

The data has an embedding column, or the task says "similar", "nearest" or "search the documents".

## Recipes

Names: the search tools take the bare table name (docs); SQL needs the schema prefix (vectordb.docs). Vector tables are not in list_tables: use list_vector_tables, or DESCRIBE vectordb.docs.

Nearest rows to a vector you already have. This is an exact search and takes any WHERE filter:

```sql
SELECT id, content, embedding <-> '[1,0,0,0]' AS distance
FROM vectordb.docs
WHERE source = 'faq.md'
ORDER BY distance
LIMIT 5;
```

<-> is Euclidean distance, <=> is cosine distance, <#> is negative inner product. For all three, smaller means closer. The vector must have the dimension of the column.

Nearest rows to a text (the server needs an embedding model). Cast to the column type that DESCRIBE shows:

```sql
SELECT id, content
FROM vectordb.docs
ORDER BY embedding <-> (SELECT embedding::FLOAT[1024] FROM ai_embed('how long is the refund window'))
LIMIT 5;
```

The search tools also exist as SQL functions, for use in joins. They return content, source and score only, so join back on content to reach other columns:

```sql
SELECT content, source, score FROM ai_vectorsearch('[1.0,0.0,0.0,0.0]', 5, 'docs');
```

```sql
SELECT d.id, s.score
FROM ai_ftssearch('E1042', 5, 'docs') s
JOIN vectordb.docs d ON d.content = s.content;
```

Insert rows. Write the vector as ARRAY[...]:

```sql
INSERT INTO vectordb.docs (id, source, content, embedding)
VALUES ('d1', 'faq.md', 'Refunds are accepted within 30 days.', ARRAY[0.12, -0.03, 0.88, 0.05]);
```

To store a text with its embedding, run SELECT embedding FROM ai_embed('the text') on its own, then put the numbers into ARRAY[...] in a second statement. UPDATE and DELETE take a normal WHERE:

```sql
UPDATE vectordb.docs SET content = 'Refunds are accepted within 60 days.' WHERE id = 'd1';
```

Creating a table or an index needs a developer account:

```sql
CREATE TABLE vectordb.docs (id VARCHAR, source VARCHAR, content VARCHAR, embedding FLOAT[4]);
```

Keyword search needs a full-text index on the text column:

```sql
CREATE INDEX docs_fts ON vectordb.docs USING fts (content);
```

## Pitfalls

- "permission denied ... restricted file scan" on a vector table means the vectordb. prefix is missing.
- In INSERT write the vector as ARRAY[...]. A bare [...] is accepted as well; a quoted '[...]' is not.
- "Array arguments must be of the same size": the query vector has the wrong dimension.
- Scores from the search tools and functions: higher is closer. Distance operators: smaller is closer. A keyword score is BM25, on a different scale; do not compare the two.
- Keyword search needs a full-text index on the table. Without one the call fails and says so. A developer account on a server that allows writes can create it with CREATE INDEX ... USING fts; otherwise ask the operator. Do not retry the same call.

## Next

- [ai](ai.md)
- [overview](overview.md)
