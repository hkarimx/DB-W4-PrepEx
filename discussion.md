## Discussion

### When to embed
Ingredients, instructions and **labels** are embedded because they belong only to the recipe and are always used together. Embedding keeps the recipe self-contained and avoids joins. It is assumed each recipe has a small number of ingredients and instructions, so document size remains small.

### PostgreSQL vs MongoDB
MongoDB is convenient for storing the JSON almost as is, but for a recipe system that may grow and needs reliable queries and constraints, PostgreSQL is the safer and more robust choice.