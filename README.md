# SQL Developer Internship - Task 2

## 📌 Task Objective
Practice *Data Insertion, Updates, Deletions, and NULL Handling* using SQL.

This task is based on the database schema created in *Task 1 (LibraryDB)*.

---

## 🗂 Files
- task1.sql → Database and table creation (Task 1).
- Insert.sql → Insert, Update, Delete, and Null handling queries (Task 2).

---

## 🔑 Concepts Used
1. *INSERT INTO* → Add rows to tables.
2. *UPDATE ... WHERE* → Modify existing records.
3. *DELETE ... WHERE* → Remove specific records.
4. *NULL Handling* → Using NULL, IS NULL, and DEFAULT values.

---

## 🚀 How to Run
1. Open MySQL Workbench (or SQLiteStudio/DB Fiddle as suggested).
2. Run task1.sql to create the database and tables.
3. Run insert.sql to insert sample data, update, delete, and test NULL handling.
4. Verify results using queries like:
   ```sql
   SELECT * FROM Books;
   SELECT * FROM Members WHERE phone IS NULL;
