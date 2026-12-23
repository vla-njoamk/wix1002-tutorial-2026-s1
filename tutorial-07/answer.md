### Question 1
## a
```java
Random r = new Random();
PrintWriter w = new PrintWriter(new FileOutputStream("integer.txt"));
for(int i = 0; i < 10; i++){
    w.println(r.nextInt(1001));
}
```
## b
```java
int max = Integer.MIN_VALUE;
Scanner sc = new Scanner(new FileInputStream("integer.txt"));
for(int i = 0; i < 10; i++){
    int num = sc.nextInt();
    System.out.println(num);
    if(num > max){
        max = num;
    }
}
System.out.println(max);
```
## c
```java
Random r = new Random();
ObjectOutputStream w = new ObjectOutputStream(new FileOutputStream("integer.dat"));
for(int i = 0; i < 10; i++){
    w.writeInt(r.nextInt(1001));
}
```
## d
```java
int total = 0;
ObjectInputStream r = new ObjectInputStream(new FileInputStream("integer.dat"));
for(int i = 0; i < 10; i++){
    int num = r.readInt();
    System.out.println(num);
    total += num;
}
System.out.println((double)total/10);
```
### Question 2
## a
```java
PrintWriter out = new PrintWriter(new FileOutputStream ("d:\\data\\matrix.txt")); // use \\
```
## b
```java
try {    
    PrintWriter out = new PrintWriter(new FileOutputStream("data.txt"));    
    out.close(); 
} 
catch (IOException e) {    
    System.out.println("Problem with file output"); 
}
```
## c
```java
int num; 
ObjectInputStream a = new ObjectInputStream(new FileInputStream("data.dat")); 
num = a.readInt(); 
a.close(); 
```
## d
```java
ObjectOutputStream o = new ObjectOutputStream (new FileOutputStream("data.dat"));
o.printChar('A'); 
o.close();
```
### 3
```java
Scanner sc = new Scanner(System.in);
String sentence = sc.nextLine();
String binary = "";
for (int i = 0; i < sentence.length(); i++) {
    int ascii = (int) sentence.charAt(i);
    String bit = Integer.toBinaryString(ascii);
    while (bit.length() < 8) {
        bit = "0" + bit;
    }
    binary += bit;
}
PrintWriter writer = new PrintWriter(new FileOutputStream("data.txt"));
writer.println(binary);
writer.close();

Scanner reader = new Scanner(new FileInputStream("data.txt"));
String storedBinary = reader.nextLine();
reader.close();
String result = "";
for (int i = 0; i < storedBinary.length(); i += 8) {
    String bit = storedBinary.substring(i, i + 8);
    int ascii = Integer.parseInt(bit, 2);
    result += (char) ascii;
}
System.out.println("Original sentence: " + result);
sc.close();
``` 
