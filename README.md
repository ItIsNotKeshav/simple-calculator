# simple-calculator

A small command-line calculator in Java, written as a practice program. It reads two whole numbers, asks which operation to run, and prints the result.

## Usage

Needs a Java JDK (any recent version).

```sh
javac calculator.java
java calculator
```

Enter two integers, then choose:

| Choice | Operation |
| --- | --- |
| 1 | Addition |
| 2 | Subtraction |
| 3 | Multiplication |
| 4 | Division (integer division) |
| 5 | Remainder |

Any other number prints "Invalid choice". Choosing 4 or 5 with a second number of 0 stops the program with an `ArithmeticException`.

## Version 1

The first version was written straight into this README rather than in a file. It prints every result at once instead of asking for an operation. It is kept here exactly as it was written; note that it has two slips (`sum=n1=n2` should be `sum=n1+n2`, and `prod=n1*n1` should be `prod=n1*n2`), which `calculator.java` fixes.

```java
import java.util.*;
public class calculator
{
    public static void main(String[] args)
    {
     Scanner obj= new Scanner(System.in);
     int n1, n2, sum, diff, prod, q, r;
     System.out.println("Enter 2 numbers");
     n1=obj.nextInt();
     n2=obj.nextInt();
     sum=n1=n2;
     diff=n1-n2;
     prod=n1*n1;
     q=n1/n2;
     r=n1%n2;
     System.out.println("Sum="+sum);
     System.out.println("Difference="+diff);
     System.out.println("Product="+prod);
     System.out.println("Quotient="+q);
     System.out.println("Remainder="+r);
    }
}
```
