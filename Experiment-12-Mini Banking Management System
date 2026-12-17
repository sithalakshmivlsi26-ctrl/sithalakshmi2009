#include <stdio.h>
#define MAX 50

struct Account
{
    int accountNumber;
    char name[50];
    char phone[15];
    float balance;
};

struct Account accounts[MAX];
int count = 0;
int nextAccountNumber = 1001;

int findAccount(int accountNumber)
{
    int i;

    for(i = 0; i < count; i++)
    {
        if(accounts[i].accountNumber == accountNumber)
            return i;
    }

    return -1;
}

void createAccount()
{
    float amount;

    if(count >= MAX)
    {
        printf("Maximum account limit reached.\n");
        return;
    }

    printf("Enter Customer Name: ");
    scanf(" %49[^\n]", accounts[count].name);

    printf("Enter Phone Number: ");
    scanf("%14s", accounts[count].phone);

    printf("Enter Initial Deposit: ");
    scanf("%f", &amount);

    if(amount < 0)
    {
        printf("Invalid amount.\n");
        return;
    }

    accounts[count].accountNumber = nextAccountNumber++;
    accounts[count].balance = amount;

    printf("Account created successfully!\n");
    printf("Account Number: %d\n",
    accounts[count].accountNumber);

    count++;
}

void deposit()
{
    int accountNumber, index;
    float amount;

    printf("Enter Account Number: ");
    scanf("%d", &accountNumber);

    index = findAccount(accountNumber);

    if(index == -1)
    {
        printf("Account not found.\n");
        return;
    }

    printf("Enter Deposit Amount: ");
    scanf("%f", &amount);

    if(amount <= 0)
    {
        printf("Invalid amount.\n");
        return;
    }

    accounts[index].balance += amount;

    printf("Deposit successful.\n");
    printf("Current Balance: Rs.%.2f\n",
    accounts[index].balance);
}

void withdraw()
{
    int accountNumber, index;
    float amount;

    printf("Enter Account Number: ");
    scanf("%d", &accountNumber);

    index = findAccount(accountNumber);

    if(index == -1)
    {
        printf("Account not found.\n");
        return;
    }

    printf("Enter Withdrawal Amount: ");
    scanf("%f", &amount);

    if(amount <= 0)
    {
        printf("Invalid amount.\n");
        return;
    }

    if(amount > accounts[index].balance)
    {
        printf("Insufficient balance.\n");
        return;
    }

    accounts[index].balance -= amount;

    printf("Withdrawal successful.\n");
    printf("Current Balance: Rs.%.2f\n",
    accounts[index].balance);
}

void checkBalance()
{
    int accountNumber, index;

    printf("Enter Account Number: ");
    scanf("%d", &accountNumber);

    index = findAccount(accountNumber);

    if(index == -1)
    {
        printf("Account not found.\n");
        return;
    }

    printf("Account Number: %d\n",
    accounts[index].accountNumber);

    printf("Customer Name: %s\n",
    accounts[index].name);

    printf("Balance: Rs.%.2f\n",
    accounts[index].balance);
}

void displayAccount()
{
    int accountNumber, index;

    printf("Enter Account Number: ");
    scanf("%d", &accountNumber);

    index = findAccount(accountNumber);

    if(index == -1)
    {
        printf("Account not found.\n");
        return;
    }

    printf("\nACCOUNT DETAILS\n");

    printf("Account Number: %d\n",
    accounts[index].accountNumber);

    printf("Customer Name: %s\n",
    accounts[index].name);

    printf("Phone Number: %s\n",
    accounts[index].phone);

    printf("Balance: Rs.%.2f\n",
    accounts[index].balance);
}

int main()
{
    int choice;

    do
    {
        printf("\nMINI BANKING MANAGEMENT SYSTEM\n");
        printf("1. Create Account\n");
        printf("2. Deposit Money\n");
        printf("3. Withdraw Money\n");
        printf("4. Check Balance\n");
        printf("5. Display Account Details\n");
        printf("6. Exit\n");

        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1: createAccount(); break;
            case 2: deposit(); break;
            case 3: withdraw(); break;
            case 4: checkBalance(); break;
            case 5: displayAccount(); break;
            case 6: printf("Thank you.\n"); break;
            default: printf("Invalid choice.\n");
        }

    } while(choice != 6);

    return 0;
}
