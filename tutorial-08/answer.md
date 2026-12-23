### Question 1
## a
```java
class Student{
}
```
## b
```java
class Student{
    String number;
}
```
## c
```java
public Student(){
    number = null;
}
```
## d
```java
public Student(String number){
    this.number = number;
}
```
## e
```java
public String getNumber(){
    return number;
}
public void setNumber(String newNumber){
    number = newNumber;
}
```
## f
```java
public void printNumber(){
    System.out.println(number);
}
```
## g
```java
Student s = new Student("123456789");
```
## h
```java
s.setNumber("987654321");
```
## i
```java
Animal a = new Animal();
```
## j
```java
Animal cat = new Animal("cat");
```
## k
```java
Number n = new Number(20,40);
```
### Question 2
## a
```java
class Digit{
}
```
## b
```java
int number;
```
## c
```java
public Digit(int newNumber){
    number = newNumber;
}
```
## d
```java
public int digitMultiplication(){
    int result = 1;
    int temp = number;
    do{
        int digit = temp%10;
        temp /= 10;
        result *= digit;
    }while(temp > 0)；
    return result;
}
```
## e
```java
public void displayDigitMultiplication(){
    System.out.println(digitMultiplication());
}
```
## f
```java
class Test {
    public static void main(String[] args) {
        Digit d = new Digit(4567);
        d.displayDigitMultiplication();
    }
}
```
### Question 3
```java
class Coordinate{
    int x;
    int y;
    public Coordinate(int x, int y){
        this.x = x;
        this.y = y;
    }
    public String getCoordinate(){
        return "(" + x + " , " + y + ")";
    }
    public void setCoordinate(int x, int y){
        this.x = x;
        this.y = y;
    }
    public void printCoordinate(){
        System.out.println("x-coordinate: " + x);
        System.out.println("y-coordinate: " + y);
    }
}
```
### Question 4
```java
public class Payment {
    public void payment(double amount) {
        System.out.println("--- Cash Payment ---");
        System.out.printf("Amount: %.2f%n%n", amount);
    }
    public void payment(double amount, String chequeNumber) {
        System.out.println("--- Cheque Payment ---");
        System.out.printf("Amount: %.2f%n", amount);
        System.out.println("Cheque Number: " + chequeNumber + "\n");
    }
    public void payment(double amount, String name, String type,String expDate, String validationCode) {
        System.out.println("--- Credit Card Payment ---");
        System.out.printf("Amount: %.2f%n", amount);
        System.out.println("Card Holder: " + name);
        System.out.println("Card Type: " + type);
        System.out.println("Expiration Date: " + expDate);
        System.out.println("Validation Code: " + "*".repeat(validationCode.length()) + "\n");
    }
}
```
### Question 5
```java
class  Connection{
    private static int count = 0;
    public Connection(){
        count++;
    }
    public void disconnect(){
        count--;
    }
    public static void displayNumberOfConnection(){
        System.out.println("Number  of connections to the server: " + count);
    }
}
```