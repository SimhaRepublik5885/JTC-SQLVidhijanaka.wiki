| COMMAND | WHAT IT DOES |
|-----|-----|
SELECT | Selects/extracts data from a database
UPDATE | Updates data in a database
DELETE | Deletes data from a database
INSERT INTO | Inserts new data into a database
CREATE DATABASE | Creates a new database
DATABASE | Modifies a database
CREATE TABLE | Creates a new table
ALTER TABLE | Modifies a table
DROP TABLE | Deletes a table
CREATE INDEX | Creates an index (search key)
DROP INDEX | Deletes an index

**Order of Sequence**:

`SELECT`⎯`FROM`⎯`WHERE`⎯`GROUP BY`⎯`HAVING`⎯`ORDER BY`⎯`LIMIT/OFFSET`

**Order of Execution**:

`FROM (or JOIN)`➡`WHERE`➡`GROUP BY`➡`HAVING`➡`SELECT`➡`(DISTINCT)`➡`ORDER BY`➡`LIMIT/OFFSET`

Why is the Order of Execution important?
* Performance Optimization: The execution order ensures that operations like filtering and grouping occur before resource-intensive tasks such as sorting.
* Data Reduction: Early filtering reduces the data set size for subsequent operations, improving efficiency.
* Accurate Results: Incorrect execution order can lead to wrong outcomes.
* Debugging Ease: Understanding the sequence helps troubleshoot and fine-tune queries.

SQL commands end with a semicolon (;). Also, text values must be inside single quotes (' '), while numbers do not need to be.