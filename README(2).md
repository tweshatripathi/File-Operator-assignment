```python
import os
from datetime import datetime

class JournalManager:

    def __init__(self):
        self.filename = "journal.txt"

    # Add New Entry
    def add_entry(self):
        entry = input("Enter your journal entry:\n")

        try:
            with open(self.filename, "a") as file:
                time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
                file.write("[" + time + "]\n")
                file.write(entry + "\n")
                file.write("-" * 40 + "\n")

            print("Entry added successfully!")

        except Exception as e:
            print("Error:", e)

    
    def view_entries(self):
        try:
            with open(self.filename, "r") as file:
                data = file.read()

                if data.strip() == "":
                    print("Journal is empty.")
                else:
                    print("\n----- Your Journal Entries -----\n")
                    print(data)

        except FileNotFoundError:
            print("No journal entries found. Please add an entry first.")

    def search_entry(self):
        keyword = input("Enter keyword or date to search: ")

        try:
            with open(self.filename, "r") as file:
                data = file.read()

                if keyword.lower() in data.lower():
                    print("\nMatching Entry:\n")
                    print(data)
                else:
                    print("No matching entry found.")

        except FileNotFoundError:
            print("Journal file does not exist.")

    def delete_entries(self):
        choice = input("Are you sure you want to delete all entries? (yes/no): ")

        if choice.lower() == "yes":
            try:
                os.remove(self.filename)
                print("All journal entries have been deleted.")

            except FileNotFoundError:
                print("No journal file found.")

        else:
            print("Deletion cancelled.")

journal = JournalManager()

while True:

    print("\n========== Personal Journal Manager ==========")
    print("1. Add New Entry")
    print("2. View All Entries")
    print("3. Search Entry")
    print("4. Delete All Entries")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        journal.add_entry()

    elif choice == "2":
        journal.view_entries()

    elif choice == "3":
        journal.search_entry()

    elif choice == "4":
        journal.delete_entries()

    elif choice == "5":
        print("Thank you for using Personal Journal Manager.")
        break

    else:
        print("Invalid option. Please enter a number between 1 and 5.")
```

```python

```

```python

```

```python

```

```python

```