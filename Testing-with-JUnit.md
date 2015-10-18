Testing your code helps you determine tell if code that you've writen actually does what it's supposed to do. It's especially important when you are working on large projects with content that changes frequently. The tests will give you a reasonable amount of certainty that the changes you made haven't really caused any damage. This article will help you get started with writing JUnit tests- I'll be testing methods in the following class.

```java
package com.example;

public class SampleMath {

  public SampleMath(){
    
  }
  
  public static void main(String[] args) {
    new SampleMath();
  }
  
  /**
   * Method to test
   * @param num1
   * @param num2
   * @return
   */
  public int addNumbers(int num1, int num2){
    return num1 + num2;
  }

}
```

# Creating a Test case

In order to run tests on your code, you start by creating a test case. You can do this by 

> *Right clicking* on your package or source folder -> *New* -> selecting *JUnit Test Case*

![Creating a JUnit test case
](https://github.com/nishtahir/MektoryJava2/blob/gh-pages/assets/creating-test-case.png?raw=true)

Eclipse will then generate a test class for you. By convention[^n] this should be the name of your class followed by the word Test in camel casing format - for my `SampleMath` class i would have `SampleMathTest`. 

```java
package com.example;

import static org.junit.Assert.*;

import org.junit.Test;

public class SampleMathTest {

  @Test
  public void test() {
    fail("Not yet implemented");
  }

}
```

All tests in `JUnit 4` have to begin with the `@Test` annotation. It lets the testing framework that it's a test that needs to be run.

> You can now choose to run your test by `Right clicking anywhere in the source -> Run As -> JUnit test`.

The JUnit test runner will open up and show you the results of the test. In my case, a red progress bar lets me know that my tests failed. 

![Failed JUnit test](https://github.com/nishtahir/MektoryJava2/blob/gh-pages/assets/test-failed.jpg?raw=true)

The bottom right corner gives a description of what kind of error caused the test to fail. In this case we have a `java.lang.AssertionError` with the message `Not yet implemented`. This is because of the template test is intended to fail when it gets to this line 

```java
fail("Not yet implemented")
```

#Testing your code
To test the `addNumbers` method, let's rename the default `test` method. While there is no fixed way of naming your test methods, it's convention to name them *test* followed by the method under test. So my method would be `testAddNumbers`. 

Next we create a new `SampleMath` object inside the test and call the `addNumbers` method.
```java
package com.example;

import static org.junit.Assert.*;

import org.junit.Test;

public class SampleMathTest {

  @Test
  public void testAddNumbers() {
    SampleMath myMath = new SampleMath();
    int result = myMath.addNumbers(10, 3);
  }

}
```

Now we need to compare the output of our code with a known good result. Since I seleted `10` and `3` for our test, we can easily compute *by hand*, the result of add those two numbers is `13`. So we will use the `assertEquals` method in the JUnit to compare our expected result to what we get from our code. 

```java
@Test
public void testAddNumbers() {
  SampleMath myMath = new SampleMath();
  int result = myMath.addNumbers(10, 3);
   
  // Compare expected to result from
  // the method under test
  assertEquals(13, result);
}
```

If everything goes well, running the test again should give you a nice green progress bar indicating that your tests pass.

![Test passes](https://github.com/nishtahir/MektoryJava2/blob/gh-pages/assets/test-passed.jpg?raw=true)