# Some Basic SQL on Posgres

For reference: [https://www.postgresqltutorial.com/postgresql-select/](https://www.postgresqltutorial.com/postgresql-select/)

Let's start with a very simple query that displays all the data in the table:

`SELECT *  FROM "public"."example";`

Now let's say we just wanted to display the first name of everyone in the example table:

`SELECT "FirstName"  FROM "public"."example";`

You can select which records get shown, using the 'WHERE' clause.  Let's say we just wanted to see the first record:

`SELECT *  FROM "public"."example" WHERE "ID" = ‘1';`
