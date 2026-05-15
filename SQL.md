# Practice Problems

Try the following problems for an enhanced practice of the concepts learned in this lab.

---

## 1. Create a New Table

Create a new table in the database named `Toys` with attributes as:

- `ID` (integer)
- `Variety` (variable length string)
- `Quantity` (integer)

Make sure the `ID` is NOT NULL.

```sql
CREATE TABLE Toys (
    ID INTEGER NOT NULL,
    Variety VARCHAR(20),
    Quantity INTEGER
);
```

---

## 2. Insert Records into the Table

Add the following entries to the table using the `INSERT` statement.

| ID | Variety       | Quantity |
|----|---------------|----------|
| 1  | Chew toy      | 20       |
| 2  | Balls         | 50       |
| 3  | Bowls         | 30       |
| 4  | Foldable bed  | 40       |

```sql
INSERT INTO Toys VALUES
    (1, 'Chew toy', 20),
    (2, 'Balls', 50),
    (3, 'Bowls', 30),
    (4, 'Foldable bed', 40);
```

---

## 3. Alter the Table

ALTER the length of `Variety` in the table to 30 characters.

```sql
ALTER TABLE Toys
MODIFY Variety VARCHAR(30);
```

---

## 4. Truncate the Table

TRUNCATE the table `Toys`.

```sql
TRUNCATE TABLE Toys;
```

---

## 5. Drop the Table

DROP the table `Toys`.

```sql
DROP TABLE Toys;
```
