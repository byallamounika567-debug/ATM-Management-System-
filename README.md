# ATM-Management-System-
# ATM Management System

balance = 10000
pin = "1234"
transactions = []

print("================================")
print("     WELCOME TO ATM SYSTEM")
print("================================")

# PIN Verification
entered_pin = input("Enter your ATM PIN: ")

if entered_pin == pin:

    while True:

        print("\n===== ATM MENU =====")
        print("1. Check Balance")
        print("2. Deposit Money")
        print("3. Withdraw Money")
        print("4. Transaction History")
        print("5. Exit")

        choice = input("Enter your choice: ")

        # Check Balance
        if choice == "1":

            print("Available Balance: ₹", balance)

        # Deposit Money
        elif choice == "2":

            amount = float(input("Enter deposit amount: ₹"))

            if amount > 0:

                balance += amount
                transactions.append(
                    f"Deposited: ₹{amount:.2f}"
                )

                print("Money Deposited Successfully!")
                print("Updated Balance: ₹", balance)

            else:
                print("Enter a valid amount.")

        # Withdraw Money
        elif choice == "3":

            amount = float(input("Enter withdrawal amount: ₹"))

            if amount <= 0:
                print("Enter a valid amount.")

            elif amount <= balance:

                balance -= amount

                transactions.append(
                    f"Withdrawn: ₹{amount:.2f}"
                )

                print("Please collect your money.")
                print("Remaining Balance: ₹", balance)

            else:

                print("Insufficient Balance!")

        # Transaction History
        elif choice == "4":

            print("\nTransaction History:")

            if transactions:

                for transaction in transactions:
                    print(transaction)

            else:
                print("No transactions available.")

        # Exit
        elif choice == "5":

            print("Thank you for using our ATM!")
            break

        else:

            print("Invalid Choice! Try Again.")

else:

    print("Incorrect PIN!")
    print("Access Denied.")