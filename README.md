class Bank_Account:
    def __init__(self , account_number ):
        self.__account_number = account_number
        
        

    def balance(self,balance):
        self.__balance = balance 
        self.__balance = balance
        print(f"The balance amount is {self.__balance}₹")

    def deposit(self,amount):
        self.__balance += amount
        print(f"Deposited {amount}₹. New balance is {self.__balance}₹")

    def withdraw_funds(self,amount):
        if amount<=self.__balance:
            self.__balance -= amount
            print(f"Withdraw amount {amount}₹. New balance is {self.__balance}₹")
        else:
            print("Insufficient amount")
    
AMOUNT = Bank_Account(8884175479 )
AMOUNT.balance(1000)
AMOUNT.deposit(500)
AMOUNT.withdraw_funds(300)
