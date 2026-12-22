# newpythonproject
Online banking system

print("Welcome to online banking")

customers = [
    {
        "name": "Colin",
        "pin": 4895,
        "balance": 1000
    },
    {
        "name": "Cat",
        "pin": 9724,
        "balance": 5000
    },
    {
        "name": "Nadia",
        "pin": 6782,
        "balance": 50
    }
]

PIN = int(input("Enter PIN:"))

    if PIN==customers:
        print("Successful")
        break
    else:
        print("incorrect PIN")
else:
    print("card blocked")
