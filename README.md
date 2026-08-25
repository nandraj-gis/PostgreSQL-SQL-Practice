# PostgreSQL SQL – Complete Practice Notes

## 1. CREATE TABLE

```sql
CREATE TABLE person (
    id INT,
    name VARCHAR(100),
    education VARCHAR(100),
    city VARCHAR(100)
);
```

---

## 2. INSERT

```sql
INSERT INTO person (id, name, education, city)
VALUES (1, 'Nandraj', 'M.Sc GIS', 'Solapur');
```

Multiple records:

```sql
INSERT INTO person (id, name, education, city)
VALUES
(2, 'Sagar', 'M.Sc IT', 'Kolhapur'),
(3, 'Rahul', 'M.Sc GIS', 'Pune');
```

---

## 3. SELECT

```sql
SELECT * FROM person;
```

Specific columns:

```sql
SELECT name, education
FROM person;
```

---

# 4. SQL CLAUSES

Important clauses:

```text
SELECT
FROM
WHERE
GROUP BY
HAVING
ORDER BY
LIMIT
OFFSET
```

Example:

```sql
SELECT city, COUNT(*)
FROM person
WHERE education = 'M.Sc GIS'
GROUP BY city
HAVING COUNT(*) > 1
ORDER BY city;
```

---

# 5. RELATIONAL OPERATORS

Used for comparison.

```text
=       Equal
<>      Not equal
!=      Not equal
>       Greater than
<       Less than
>=      Greater than or equal
<=      Less than or equal
```

Example:

```sql
SELECT *
FROM person
WHERE id > 1;
```

---

# 6. LOGICAL OPERATORS

### AND

Both conditions must be true.

```sql
SELECT *
FROM person
WHERE city = 'Pune'
AND education = 'M.Sc GIS';
```

### OR

At least one condition must be true.

```sql
SELECT *
FROM person
WHERE city = 'Pune'
OR city = 'Solapur';
```

### NOT

Condition reverse करते.

```sql
SELECT *
FROM person
WHERE NOT city = 'Pune';
```

---

# 7. BETWEEN

Range check करण्यासाठी.

```sql
SELECT *
FROM person
WHERE id BETWEEN 1 AND 3;
```

**BETWEEN is inclusive** — म्हणजे 1 आणि 3 दोन्ही included आहेत.

---

# 8. DISTINCT

Duplicate values काढण्यासाठी.

```sql
SELECT DISTINCT city
FROM person;
```

Unique cities मिळतील.

---

# 9. ORDER BY

Data sort करण्यासाठी.

### Ascending

```sql
SELECT *
FROM person
ORDER BY name ASC;
```

### Descending

```sql
SELECT *
FROM person
ORDER BY name DESC;
```

---

# 10. COUNT()

Records count करण्यासाठी.

```sql
SELECT COUNT(*)
FROM person;
```

Column count:

```sql
SELECT COUNT(name)
FROM person;
```

---

# 11. AVG()

Average value काढण्यासाठी.

```sql
SELECT AVG(id)
FROM person;
```

---

# 12. MIN()

Minimum value:

```sql
SELECT MIN(id)
FROM person;
```

---

# 13. MAX()

Maximum value:

```sql
SELECT MAX(id)
FROM person;
```

---

# 14. String Functions

### UPPER()

```sql
SELECT UPPER(name)
FROM person;
```

### LOWER()

```sql
SELECT LOWER(name)
FROM person;
```

### LENGTH()

```sql
SELECT LENGTH(name)
FROM person;
```

### CONCAT()

```sql
SELECT CONCAT(name, ' - ', city)
FROM person;
```

### SUBSTRING()

```sql
SELECT SUBSTRING(name, 1, 3)
FROM person;
```

---

# 15. UPDATE

```sql
UPDATE person
SET city = 'Pune'
WHERE id = 2;
```

⚠️ `WHERE` विसरल्यास अनेक/all records update होऊ शकतात.

---

# 16. DELETE

```sql
DELETE FROM person
WHERE id = 2;
```

⚠️ `WHERE` नसल्यास table मधील सर्व records delete होऊ शकतात.

---

# 17. PRIMARY KEY

Primary Key प्रत्येक record ला unique identity देते.

```sql
CREATE TABLE persons (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    education VARCHAR(100)
);
```

Primary Key:

* Duplicate value allowed नाही
* NULL allowed नाही

---

# 18. UNIQUE

Duplicate value prevent करण्यासाठी.

```sql
CREATE TABLE persons (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE
);
```

`email` duplicate असू शकत नाही.

---

# 19. CHECK CONSTRAINT

Column मध्ये specific condition enforce करण्यासाठी.

```sql
CREATE TABLE student (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    age INT CHECK (age >= 18)
);
```

`age = 15` insert केल्यास ❌ error.

---

# 20. ALTER TABLE

Existing table मध्ये changes करण्यासाठी.

### Add column

```sql
ALTER TABLE person
ADD COLUMN age INT;
```

### Rename column

```sql
ALTER TABLE person
RENAME COLUMN name TO full_name;
```

### Change data type

```sql
ALTER TABLE person
ALTER COLUMN age TYPE INTEGER;
```

### Drop column

```sql
ALTER TABLE person
DROP COLUMN age;
```

---

# 21. FOREIGN KEY

दोन tables मध्ये relationship तयार करण्यासाठी.

```sql
CREATE TABLE department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(100)
);
```

```sql
CREATE TABLE employee (
    emp_id INT PRIMARY KEY,
    name VARCHAR(100),
    dept_id INT,
    FOREIGN KEY (dept_id)
    REFERENCES department(dept_id)
);
```

इथे:

```text
department.dept_id
        ↑
        |
employee.dept_id
```

---

# 22. Relationships & Types

### One-to-One

```text
Person → Passport
```

एका person कडे एक passport.

### One-to-Many

```text
Department → Employees
```

एका department मध्ये अनेक employees.

### Many-to-Many

```text
Students ↔ Courses
```

एक student अनेक courses घेऊ शकतो आणि एक course अनेक students कडे असू शकतो.

यासाठी **junction/bridge table** वापरतात.

---

# 23. VIEW

View म्हणजे saved SQL query चे virtual table.

```sql
CREATE VIEW gis_persons AS
SELECT name, education, city
FROM person
WHERE education = 'M.Sc GIS';
```

View पाहण्यासाठी:

```sql
SELECT *
FROM gis_persons;
```

View delete:

```sql
DROP VIEW gis_persons;
```

---

# 24. STORED PROCEDURE

Database मध्ये reusable logic store करण्यासाठी.

```sql
CREATE PROCEDURE add_person(
    p_id INT,
    p_name VARCHAR,
    p_education VARCHAR,
    p_city VARCHAR
)
LANGUAGE SQL
AS $$
    INSERT INTO person
    VALUES (p_id, p_name, p_education, p_city);
$$;
```

Procedure execute:

```sql
CALL add_person(
    4,
    'Amit',
    'M.Sc GIS',
    'Mumbai'
);
```

---

# 25. CTE – Common Table Expression

Complex query readable करण्यासाठी temporary named result तयार करता येतो.

```sql
WITH gis_persons AS (
    SELECT *
    FROM person
    WHERE education = 'M.Sc GIS'
)
SELECT *
FROM gis_persons;
```

Basic structure:

```sql
WITH name AS (
    SELECT ...
)
SELECT ...
FROM name;
```

---

# 26. INFORMATION_SCHEMA

Table structure check करण्यासाठी:

```sql
SELECT
    column_name,
    data_type,
    is_nullable
FROM information_schema.columns
WHERE table_name = 'persons';
```

Constraints check:

```sql
SELECT
    constraint_name,
    constraint_type
FROM information_schema.table_constraints
WHERE table_name = 'persons';
```

---

# 🎯 PRACTICE CHALLENGE

### Level 1

* [ ] Create a table
* [ ] Insert 5 records
* [ ] Select all records
* [ ] Select specific columns
* [ ] Use WHERE
* [ ] Use UPDATE
* [ ] Use DELETE

### Level 2

* [ ] Use `AND`
* [ ] Use `OR`
* [ ] Use `NOT`
* [ ] Use `BETWEEN`
* [ ] Use `DISTINCT`
* [ ] Use `ORDER BY`
* [ ] Use `COUNT`
* [ ] Use `AVG`
* [ ] Use `MIN`
* [ ] Use `MAX`

### Level 3

* [ ] Create PRIMARY KEY
* [ ] Create UNIQUE constraint
* [ ] Create CHECK constraint
* [ ] Use ALTER TABLE
* [ ] Create FOREIGN KEY
* [ ] Create table relationships
* [ ] Create a VIEW
* [ ] Create a STORED PROCEDURE
* [ ] Create a CTE

# 🧠 Quick Revision

```text
CREATE       → Create table
INSERT       → Add data
SELECT       → Read data
UPDATE       → Modify data
DELETE       → Remove data

WHERE        → Filter
GROUP BY     → Group
HAVING       → Filter groups
ORDER BY     → Sort
DISTINCT     → Remove duplicates
BETWEEN      → Range

COUNT        → Count
AVG          → Average
MIN          → Minimum
MAX          → Maximum

PRIMARY KEY  → Unique identity
UNIQUE       → No duplicate values
FOREIGN KEY  → Table relationship
CHECK        → Condition

VIEW         → Virtual table
PROCEDURE    → Stored reusable logic
CTE          → Temporary named query result
ALTER        → Modify table structure
```
