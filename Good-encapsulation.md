Encapsulation is a fundamental part of object oriented programing in Java. It's a way of wrapping your fields in a neat packackage so that it all functions together as a unit. This way you can selectively expose parts of your class to other parts of the program. It's good practice to encapsulate your code by making all of your fields *private* and expose access to fields through *getters* and *setters*. 

> Getters and setters are pretty much just methods that get/set the value of a field. 

#Making write only fields

 Consider the following example

```java
public class Secret {
  
  //Setting a variable to public makes
  //its contents open to all parts of the 
  //program
  public String secretPassword;

}
```

Creating an object of the class allows me to change it's content and read it back later.

 ```java
 Secret mySecret = new Secret();

 //I can set the value of secretPassword
 mySecret.secretPassword = "123456";

 // As well as read the contents later
 System.out.println(mySecret.secretPassword);
```

I can make `secretPassword` **write only** by setting the variable to `private` and creating only a *setter* for it.

```java
public class Secret {
  
  // No other class can now change this
  // value directly
  private String secretPassword;

  // Void because i'm not returning
  // anything, just setting the value
  public void setSecretPassword(String secretPassword){
     // Here i'm setting the value of secretPassword
     this.secretPassword = secretPassword;
  }
}
```

Now there is no way to read the value of `secretPassword` only change its contents.

 ```java
 Secret mySecret = new Secret();

 mySecret.secretPassword = "123456";  // attempting to do this
                                      // will result in an error

 // You can only set the value using the setter method
 mySecret.setSecretPassword("123456"); // This should work just fine
```

#Making read only fields
The reverse problem would be wanting to create a value that is **read only**. This is done by making your field variables private and creating only getters

```java
public class BankingInfo {
  
  private int accountBalance;

  //We are returning a integer
  //No parameters because we aren't changing anything
  public int getAccountBalance(){
     return accountBalance;
  }
}
```

We can then retrieve the value stored in `accountBalance` later through the getter.
```java
BankingInfo myBankInfo = new BankingInfo();

 // We can only retrieve the balance through the getter
int myBalance =  myBankInfo.getAccountBalance());
```