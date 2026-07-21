# Short Response: JOIN Queries and Connecting to Postgres

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is the difference between `INNER JOIN` and `LEFT JOIN`? Give a concrete example of when you would use each.

**Your answer:**

The difference between `INNER JOIN` and `LEFT JOIN` are that inner join combines rows from two tables where the condition is true, for example if you had a table with baseball teams and another table with results from baseball games and you wanted to know the result of baseball games from a specific team you could have a condition to if the id matches on both tables an inner join would show you the results of a specific teams' games, compared to a left join which returns all rows from the left tables even if the right table has no match, you could use this if you wanted to check if a team even played on a specific date, if it returns null you know that team did not have a game as no score result is available.

## Question 2

Look at this query. What will it return, and why do users with zero bookmarks still appear in the results?

```sql
SELECT users.username, COUNT(bookmarks.bookmark_id) AS total_bookmarks
FROM users
LEFT JOIN bookmarks ON users.user_id = bookmarks.user_id
GROUP BY users.user_id;
```

**Your answer:**

This query would return a list of every user and the amount of bookmarks they have regardless if they have any or not due to the `LEFT JOIN` which returns all users and `LEFT JOIN` preserves every user row even if no bookmarks were to match that would mean that unmatched rows would count as zero and users with zero bookmarks would still appear in the results

## Question 3

What is the `pg` library and why can't you write SQL directly in a `.js` file without it? And what is a connection pool?

**Your answer:**

The pg library acts as a bridge between a node application and postgres, this means that it converts sql into javascript object that the server can actually work with. This is because node.js has no built in way to communicate with postgres's wire protocol and thats where pg comes in. A connection pool is what manages connection to your postgres and acts as a sort of middleware that uses the host and port and database name to send queries from js to postgres.

## Question 4

What is a parameterized query and what problem does it solve? Rewrite the unsafe query below as a safe parameterized query using `pg`:

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

A parameterized query is a parameter that uses a placeholder like $1 instead of the actual value so that the database can handle information safely. The database treats whatever value is in the placeholder as a plain value and can prevent any disruption such as a username that might include input that could even run an SQL query on its own.

```js
pool.query("SELECT * FROM users WHERE username = $1", [username]);
```
