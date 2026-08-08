import datetime
import os

FILE_NAME = "diary.txt"


def add_entry():
    date = datetime.datetime.now().strftime("%Y-%m-%d %H:%M")
    print("\nWrite your diary entry below.")
    print("Type 'done' on a new line when you are finished.\n")

    lines = []
    while True:
        line = input()
        if line.strip().lower() == "done":
            break
        lines.append(line)

    entry_text = "\n".join(lines)

    with open(FILE_NAME, "a") as file:
        file.write("Date: " + date + "\n")
        file.write(entry_text + "\n")
        file.write("-" * 40 + "\n")

    print("\nEntry saved successfully!\n")


def view_entries():
    if not os.path.exists(FILE_NAME):
        print("\nNo entries found yet.\n")
        return

    with open(FILE_NAME, "r") as file:
        content = file.read()

    if content.strip() == "":
        print("\nNo entries found yet.\n")
    else:
        print("\n" + content)


def search_entries():
    keyword = input("\nEnter keyword to search: ").strip().lower()

    if not os.path.exists(FILE_NAME):
        print("\nNo entries found yet.\n")
        return

    with open(FILE_NAME, "r") as file:
        entries = file.read().split("-" * 40)

    found = False
    for entry in entries:
        if keyword in entry.lower() and entry.strip() != "":
            print(entry.strip())
            print("-" * 40)
            found = True

    if not found:
        print("\nNo matching entries found.\n")


def delete_all_entries():
    confirm = input("\nAre you sure you want to delete all entries? (yes/no): ").strip().lower()
    if confirm == "yes":
        open(FILE_NAME, "w").close()
        print("\nAll entries deleted.\n")
    else:
        print("\nCancelled.\n")


def show_menu():
    print("\n========== PERSONAL DIARY ==========")
    print("1. Add New Entry")
    print("2. View All Entries")
    print("3. Search Entries")
    print("4. Delete All Entries")
    print("5. Exit")
    print("=====================================")


def main():
    while True:
        show_menu()
        choice = input("Enter your choice (1-5): ").strip()

        if choice == "1":
            add_entry()
        elif choice == "2":
            view_entries()
        elif choice == "3":
            search_entries()
        elif choice == "4":
            delete_all_entries()
        elif choice == "5":
            print("\nGoodbye! Take care.\n")
            break
        else:
            print("\nInvalid choice. Please try again.\n")


main()
