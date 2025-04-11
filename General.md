## Application for learning and repeating words

### This app is an easy way to learn and review new information
**Order of adding and learning words:**
1. In order to be able to study and train, you need to add a deck  
2. After adding the deck, add words  
3. Now you can go to training  

For quick deployment and launch, you need:
1. Create a postgres database named: **GameWpf**
2. Сreate tables with scripts:
```sql
-- DROP TABLE IF EXISTS public."Colods";

CREATE TABLE IF NOT EXISTS public."Colods"
(
    "Id" bigint NOT NULL GENERATED ALWAYS AS IDENTITY ( INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 9223372036854775807 CACHE 1 ),
    "Name" text COLLATE pg_catalog."default",
    "IsChecked" boolean,
    "Progress" bigint,
    "WordCount" bigint
);

-- DROP TABLE IF EXISTS public."Words";

CREATE TABLE IF NOT EXISTS public."Words"
(
    "Id" bigint,
    "Word" text COLLATE pg_catalog."default",
    "Translate" text COLLATE pg_catalog."default",
    "IsChecked" boolean,
    "Progress" bigint,
    "Colods" bigint
);
```