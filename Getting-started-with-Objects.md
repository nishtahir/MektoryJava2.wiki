Objects are nice ways of creating small groups of related data. The help you model the real world just as it is. You can define a `Movie` in your program and treat it just as you would a table in the real world. Just like a real movie, it could have a `name`, how long it runs `runningTime` a list of actors/actresses as its `cast` and a `rating`. 

```java
public class Movie {
   //These are field variables also known as
   //attributes of the class
   String name;
   
   //You use any data type here
   String[] cast;
   
   int runningTime;
   
   int rating;
}
```

You create Objects in your program by using `new` operator. 

```java
Movie myFavoriteMovie = new Movie();
```

now the variable `myFavoriteMovie ` is now available to use. The next step is to give our fields values. This is done using the `.` separator.

```java
// Create a new Object
Movie myFavoriteMovie = new Movie();

// Fill out the attributes for use later
myFavoriteMovie.name = "Iron Man";
myFavoriteMovie.runnintTime = 126;
myFavoriteMovie.rating = 5;

String[] castOfIronMan = {"Robert Downey Jr.", 
    "Terrence Howard", 
    "Jeff Bridges", 
    "Gwyneth Paltrow"};

myFavoriteMovie.cast = castOfIronMan; 


//I can also use fields added to my object 
//just like anyother variable
System.out.println("My favorite movie is " + myFavoriteMovie.name);
```

The output of this when run is `My favorite movie is Iron Man`.

Objects can also have methods which describe their behavior. The methods can also be accessed using the `.` separator. 

```java
public class Movie{
   //These are field variables also known as
   //attributes of the class
   String name;
   
   //You use any data type here
   String[] cast;
   
   int runningTime;
   
   int rating;

	//This method returns a string containing 
	//all the attributes in the class
   public String toString(){
   		return "Name: " + name 
   		+ ", Running time: " + runningTime 
   		+ ", Rating: " + rating
   		+ ", Cast: " + Arrays.toString(cast);
   }
}
```

I can then use my `toString` method this way - 

```java
String movieInformation = myMovieObject.toString();
```

#Constructors
Constructors are used to create objects from classes. When used they are followed by the `new` keyword when creating objects - for example `new Animal();`. They behave like methods in the sense that they can take in parameters such as when creating a scanner - `new Scanner(System.in);`. You specify constructors in your code this way - 

```java
public class Animal {
   /**
   * Constructor - Notice that the name of the
   * class is used after the keyword public
   *
   * A constructor with no parameters is also known as
   * a default/no argument constructor 
   */
   public Animal( /* your parameters here */ ){
     /* you can add code here */
   }
   
   /**
   * Your code can have more than one 
   * constructor. However, the list of parameters
   * have to be different
   */
   public Animal (String name, boolean isPet){
   
   }
}
```

Constructors contain code that is run whenever a new object is created. The code that is run depends on which constructor follows the `new` operator. For example - 

```java
public class Cat {

   public Cat() {
     System.out.println("I hate Mondays!");
   }
   
   public Cat(boolean giveFood){
     if(giveFood == true){
       System.out.println("A full cat is a happy cat!");
     } else {
       System.out.println("All this way and not even a snack?"
       + " You disapoint me John.");
     }
   }
}
```

Creating a new `Cat` using the no argument constructor results in the following output

```java
code:
   Cat myCat = new Cat();
   
output:
   I hate Mondays!
```

Creating a cat object using the second constructor in the class however results in this output

```java
code:
   Cat myCat = new Cat(true);
   
output:
   A full cat is a happy cat!
```

> Every class **must** have at least one constructor. If you do not provide one, a **default** no argument constructor will be added for you automatically. On the other hand, If you do provide your own constructor, a default constructor will not be provided
