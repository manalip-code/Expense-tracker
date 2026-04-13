# Expense-tracker
import json

# File to store expenses
FILE_NAME = "expenses.json"

# Load expenses from file
def load_expenses():
    try:
        with open(FILE_NAME, "r") as file:

            return json.load(file)
    except FileNotFoundError:
        return []

# Save expenses to file
def save_expenses(expenses):
    with open(FILE_NAME, "w") as file:
        json.dump(expenses, file, indent=4)

# Add expense
def add_expense(expenses):
    amount = float(input("Enter amount: "))
    category = input("Enter category: ")
    
    expense = {
        "amount": amount,
        "category": category
    }
    
    expenses.append(expense)
    save_expenses(expenses)
    print(" Expense added successfully!")

# View all expenses
def view_expenses(expenses):
    if not expenses:
        print("No expenses found.")
        return
    
    print("\n All Expenses:")
    
    for i, exp in enumerate(expenses, start=1):
        print(f"{i}. ₹{exp['amount']} - {exp['category']}")

# Show total spent
def total_expense(expenses):
    total = sum(exp["amount"] for exp in expenses)
    print(f"\n Total Spent: ₹{total}")

# Main menu
def main():
    expenses = load_expenses()
    
    while True:
        print("\n--- Expense Tracker ---")
        print("1. Add Expense")
        print("2. View Expenses")
        print("3. Show Total")
        print("4. Exit")
        
        choice = input("Choose an option: ")
        
        if choice == "1":
            add_expense(expenses)
        elif choice == "2":
            view_expenses(expenses)
        elif choice == "3":
            total_expense(expenses)
        elif choice == "4":
            print("Exiting... ")
            break
        
        
        'else'
            

