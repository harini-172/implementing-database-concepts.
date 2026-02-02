# implementing-database-concepts
import sqlite3

# -------------------------------
# 1. Connect to Database
# -------------------------------
conn = sqlite3.connect("school.db")  # Create or connect to database
cursor = conn.cursor()

# -------------------------------
# 2. Create Table
# -------------------------------
cursor.execute("""
CREATE TABLE IF NOT EXISTS Students (
    StudentID INTEGER PRIMARY KEY AUTOINCREMENT,
    Name TEXT NOT NULL,
    Age INTEGER,
    Grade TEXT
)
""")
conn.commit()

# -------------------------------
# 3. Insert Records
# -------------------------------
students = [
    ("Alice", 20, "A"),
    ("Bob", 21, "B"),
    ("Charlie", 19, "A")
]

cursor.executemany("INSERT INTO Students (Name, Age, Grade) VALUES (?, ?, ?)", students)
conn.commit()
print("Records inserted successfully.\n")

# -------------------------------
# 4. Display Records
# -------------------------------
print("All Students:")
cursor.execute("SELECT * FROM Students")
for row in cursor.fetchall():
    print(row)

# -------------------------------
# 5. Delete a Record
# -------------------------------
delete_id = 2  # Delete student with StudentID = 2
cursor.execute("DELETE FROM Students WHERE StudentID = ?", (delete_id,))
conn.commit()
print(f"\nStudent with ID {delete_id} deleted.\n")

# -------------------------------
# 6. Display Records After Deletion
# -------------------------------
print("Students After Deletion:")
cursor.execute("SELECT * FROM Students")
for row in cursor.fetchall():
    print(row)

# -------------------------------
# 7. Close Connection
# -------------------------------
conn.close()

output
Records inserted successfully.

All Students:
(1, 'Alice', 20, 'A')
(2, 'Bob', 21, 'B')
(3, 'Charlie', 19, 'A')

Student with ID 2 deleted.

Students After Deletion:
(1, 'Alice', 20, 'A')
(3, 'Charlie', 19, 'A')
