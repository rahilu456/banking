# banking
Banking Management System using C++ with OOP concepts, file handling and exception handling.
#include<iostream>
#include<fstream>
#include<cstdlib>
#include<vector>
#include<map>
#include<string>
using namespace std;

#define MIN_BALANCE 500

class InsufficientFunds {};
class AccountNotFound {};

class Account
{
private:
    long accountNumber;
    string firstName;
    string lastName;
    float balance;

    static long NextAccountNumber;

public:
    Account() {}

    Account(string fname, string lname, float balance);

    long getAccNo() { return accountNumber; }
    string getFirstName() { return firstName; }
    string getLastName() { return lastName; }
    float getBalance() { return balance; }

    void Deposit(float amount);
    void Withdraw(float amount);

    static void setLastAccountNumber(long accountNumber);
    static long getLastAccountNumber();

    friend ofstream & operator<<(ofstream &ofs, Account &acc);
    friend ifstream & operator>>(ifstream &ifs, Account &acc);
    friend ostream & operator<<(ostream &os, Account &acc);
};

long Account::NextAccountNumber = 0;


// BANK CLASS

class Bank
{
private:
    map<long, Account> accounts;

    void SaveToFile();

public:
    Bank();

    Account OpenAccount(string fname, string lname, float balance);
    Account BalanceEnquiry(long accountNumber);
    Account Deposit(long accountNumber, float amount);
    Account Withdraw(long accountNumber, float amount);

    void CloseAccount(long accountNumber);
    void ShowAllAccounts();

    ~Bank();
};


// MAIN FUNCTION

int main()
{
    Bank b;
    Account acc;

    int choice;
    string fname, lname;
    long accountNumber;
    float balance, amount;

    cout << "*** BANKING MANAGEMENT SYSTEM ***" << endl;

    do
    {
        cout << "\n\tSelect one option below";
        cout << "\n\t1. Open an Account";
        cout << "\n\t2. Balance Enquiry";
        cout << "\n\t3. Deposit";
        cout << "\n\t4. Withdrawal";
        cout << "\n\t5. Close an Account";
        cout << "\n\t6. Show All Accounts";
        cout << "\n\t7. Quit";

        cout << "\n\nEnter your choice: ";
        cin >> choice;

        try
        {
            switch(choice)
            {
                case 1:
                    cout << "Enter First Name: ";
                    cin >> fname;

                    cout << "Enter Last Name: ";
                    cin >> lname;

                    cout << "Enter Initial Balance: ";
                    cin >> balance;

                    acc = b.OpenAccount(fname, lname, balance);

                    cout << "\nCongratulations! Account Created Successfully.\n";
                    cout << acc;
                    break;

                case 2:
                    cout << "Enter Account Number: ";
                    cin >> accountNumber;

                    acc = b.BalanceEnquiry(accountNumber);

                    cout << "\nYour Account Details:\n";
                    cout << acc;
                    break;

                case 3:
                    cout << "Enter Account Number: ";
                    cin >> accountNumber;

                    cout << "Enter Amount to Deposit: ";
                    cin >> amount;

                    acc = b.Deposit(accountNumber, amount);

                    cout << "\nAmount Deposited Successfully.\n";
                    cout << acc;
                    break;

                case 4:
                    cout << "Enter Account Number: ";
                    cin >> accountNumber;

                    cout << "Enter Amount to Withdraw: ";
                    cin >> amount;

                    acc = b.Withdraw(accountNumber, amount);

                    cout << "\nAmount Withdrawn Successfully.\n";
                    cout << acc;
                    break;

                case 5:
                    cout << "Enter Account Number: ";
                    cin >> accountNumber;

                    b.CloseAccount(accountNumber);

                    cout << "\nAccount Closed Successfully.\n";
                    break;

                case 6:
                    b.ShowAllAccounts();
                    break;

                case 7:
                    cout << "\nThank you for using our Banking System!\n";
                    break;

                default:
                    cout << "\nPlease Enter a Correct Choice!\n";
            }
        }
        catch(InsufficientFunds)
        {
            cout << "\nError: Minimum balance of Rs. 500 must be maintained!\n";
        }
        catch(AccountNotFound)
        {
            cout << "\nError: Account Number Not Found!\n";
        }
        catch(const char* msg)
        {
            cout << "\nError: " << msg << endl;
        }

    } while(choice != 7);

    return 0;
}


// ACCOUNT CONSTRUCTOR

Account::Account(string fname, string lname, float balance)
{
    NextAccountNumber++;

    accountNumber = NextAccountNumber;
    firstName = fname;
    lastName = lname;
    this->balance = balance;
}


// DEPOSIT FUNCTION

void Account::Deposit(float amount)
{
    if(amount <= 0)
        throw "Deposit amount must be greater than zero.";

    balance += amount;
}


// WITHDRAW FUNCTION

void Account::Withdraw(float amount)
{
    if(amount <= 0)
        throw "Withdrawal amount must be greater than zero.";

    if(balance - amount < MIN_BALANCE)
        throw InsufficientFunds();

    balance -= amount;
}


// STATIC FUNCTIONS

void Account::setLastAccountNumber(long accountNumber)
{
    NextAccountNumber = accountNumber;
}

long Account::getLastAccountNumber()
{
    return NextAccountNumber;
}


// FILE OUTPUT OPERATOR

ofstream & operator<<(ofstream &ofs, Account &acc)
{
    ofs << acc.accountNumber << endl;
    ofs << acc.firstName << endl;
    ofs << acc.lastName << endl;
    ofs << acc.balance << endl;

    return ofs;
}


// FILE INPUT OPERATOR

ifstream & operator>>(ifstream &ifs, Account &acc)
{
    ifs >> acc.accountNumber;
    ifs >> acc.firstName;
    ifs >> acc.lastName;
    ifs >> acc.balance;

    return ifs;
}


// DISPLAY OUTPUT OPERATOR

ostream & operator<<(ostream &os, Account &acc)
{
    os << "First Name: " << acc.getFirstName() << endl;
    os << "Last Name: " << acc.getLastName() << endl;
    os << "Account Number: " << acc.getAccNo() << endl;
    os << "Balance: Rs. " << acc.getBalance() << endl;

    return os;
}


// BANK CONSTRUCTOR

Bank::Bank()
{
    Account account;
    ifstream infile("Bank.data");

    if(!infile)
        return;

    while(infile >> account)
    {
        accounts.insert(
            pair<long, Account>(account.getAccNo(), account)
        );
    }

    if(!accounts.empty())
    {
        Account::setLastAccountNumber(accounts.rbegin()->first);
    }

    infile.close();
}


// SAVE DATA TO FILE

void Bank::SaveToFile()
{
    ofstream outfile("Bank.data", ios::trunc);

    map<long, Account>::iterator itr;

    for(itr = accounts.begin(); itr != accounts.end(); itr++)
    {
        outfile << itr->second;
    }

    outfile.close();
}


// OPEN ACCOUNT

Account Bank::OpenAccount(string fname, string lname, float balance)
{
    if(balance < MIN_BALANCE)
        throw "Initial balance must be at least Rs. 500.";

    Account account(fname, lname, balance);

    accounts.insert(
        pair<long, Account>(account.getAccNo(), account)
    );

    SaveToFile();

    return account;
}


// BALANCE ENQUIRY

Account Bank::BalanceEnquiry(long accountNumber)
{
    map<long, Account>::iterator itr;

    itr = accounts.find(accountNumber);

    if(itr == accounts.end())
        throw AccountNotFound();

    return itr->second;
}


// DEPOSIT

Account Bank::Deposit(long accountNumber, float amount)
{
    map<long, Account>::iterator itr;

    itr = accounts.find(accountNumber);

    if(itr == accounts.end())
        throw AccountNotFound();

    itr->second.Deposit(amount);

    SaveToFile();

    return itr->second;
}


// WITHDRAW

Account Bank::Withdraw(long accountNumber, float amount)
{
    map<long, Account>::iterator itr;

    itr = accounts.find(accountNumber);

    if(itr == accounts.end())
        throw AccountNotFound();

    itr->second.Withdraw(amount);

    SaveToFile();

    return itr->second;
}


// CLOSE ACCOUNT

void Bank::CloseAccount(long accountNumber)
{
    map<long, Account>::iterator itr;

    itr = accounts.find(accountNumber);

    if(itr == accounts.end())
        throw AccountNotFound();

    accounts.erase(itr);

    SaveToFile();
}


// SHOW ALL ACCOUNTS

void Bank::ShowAllAccounts()
{
    map<long, Account>::iterator itr;

    if(accounts.empty())
    {
        cout << "\nNo Accounts Available!\n";
        return;
    }

    for(itr = accounts.begin(); itr != accounts.end(); itr++)
    {
        cout << "\nAccount " << itr->first << endl;
        cout << itr->second << endl;
    }
}


// BANK DESTRUCTOR

Bank::~Bank()
{
    SaveToFile();
}
