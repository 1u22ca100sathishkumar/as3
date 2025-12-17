# as3
1. Use if-else to find the greatest of 3 numbers

(a = 10, b = 23, c = 5)

class GreatestOfThree {
    public static void main(String[] args) {
        int a = 10, b = 23, c = 5;

        if (a > b && a > c) {
            System.out.println("a is the greatest");
        } else if (b > a && b > c) {
            System.out.println("b is the greatest");
        } else {
            System.out.println("c is the greatest");
        }
    }
}


Output:

b is the greatest

2. Implement a Calculator using Switch statement
import java.util.Scanner;

class Calculator {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter first number: ");
        int a = sc.nextInt();

        System.out.print("Enter second number: ");
        int b = sc.nextInt();

        System.out.print("Choose operator (+, -, *, /): ");
        char op = sc.next().charAt(0);

        switch (op) {
            case '+':
                System.out.println("Result: " + (a + b));
                break;
            case '-':
                System.out.println("Result: " + (a - b));
                break;
            case '*':
                System.out.println("Result: " + (a * b));
                break;
            case '/':
                System.out.println("Result: " + (a / b));
                break;
            default:
                System.out.println("Invalid Operator");
        }
        sc.close();
    }
}

3. Print only even numbers between 1 to 20 using for loop
class EvenNumbers {
    public static void main(String[] args) {
        for (int i = 1; i <= 20; i++) {
            if (i % 2 == 0) {
                System.out.println(i);
            }
        }
    }
}

4. Print multiplication table of 10 using while loop
class TableOfTen {
    public static void main(String[] args) {
        int i = 1;

        while (i <= 10) {
            System.out.println("10 x " + i + " = " + (10 * i));
            i++;
        }
    }
}

5. Print only odd numbers using continue statement in a loop
class OddNumbers {
    public static void main(String[] args) {
        for (int i = 1; i <= 20; i++) {

            if (i % 2 == 0) {
                continue; // skip even numbers
            }
            System.out.println(i);
        }
    }
}
