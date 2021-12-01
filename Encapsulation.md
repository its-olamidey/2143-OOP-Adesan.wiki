# **Encapsulation**

An encapsulation refers to the wrapping up of data from various sources under a single unit. This is the mechanism that links code and data that the code manipulates. Another way of viewing encapsulation is as a shield that prevents the code from accessing outside data. Encapsulation can be good for data hiding , code reusability and it also used for testing code. Encapsulation is anything dealing with implementation.

```// SECURE ENCAPSULATION EXAMPLE
class Account {
// When balance private! Even derived classes cannot
// gain access to it.
private:
    double balance;
public:
// Balance can only be accessed by public methods
    bool withDraw (double amnt){
        if (balance - amnt > 0){
            balance -= amnt;
            return true;
        }
        return false;
    }
};

// Inheriting Account doesn't give access to private data members
class BankClient: public Account{
    bool useATM(double amnt){
        balance += amnt; //ERROR!!
        if(withDraw(amnt)){
            return true;
        }
        return false
    }
};