# Array
An array is a data structure used in programming to store a collection of elements, typically of the same type, in a contiguous block of memory. Each element in an array can be accessed using an index, which represents its position within the array. Arrays are useful for organizing and managing data efficiently, especially when you need to perform operations on multiple items.


**Java array** is an object which contains elements of a similar data type. Additionally, The elements of an array are stored in a contiguous memory location. It is a data structure where we store similar elements. We can store only a fixed set of elements in a Java array.

Array in Java is index-based, the first element of the array is stored at the 0th index, 2nd element is stored on 1st index and so on.

Java arrays implement the Serializable and Cloneable interfaces and derive from the Object class.

**Advantages** <br/>
Code Optimization: It makes the code optimized, we can retrieve or sort the data efficiently.
Random access: We can get any data located at an index position.


**Disadvantages**
Size Limit: Arrays have a fixed size and do not grow dynamically at runtime.



**Types of Array in java** <br/>
There are two types of array.<br/>

**Single Dimensional Array**<br/>
**Multidimensional Array**<br/>

**Single-Dimensional Array in Java**<br/>
A single-dimensional array in Java is a linear collection of elements of the same data type. It is declared and instantiated using the following syntax:

dataType[] arr; (or)  
dataType []arr; (or)  
dataType arr[];  


**Instantiation of an Array in Java**

arrayRefVar=new datatype[size];  



**Example of Java Array** <br/>
//Java Program to illustrate how to declare, instantiate, initialize    <br/>
//and traverse the Java array.    <br/>
public class Main{    
 public static void main(String args[]){    
    //declaration and instantiation of an array  
    int a[]=new int[5];  
    a[0]=10;//initialization    
    a[1]=20;    
    a[2]=70;    
    a[3]=40;    
    a[4]=50;    
    //traversing array    
    for(int i=0;i<a.length;i++){//length is the property of array    
        System.out.println(a[i]);    
    }  
 }  
}    


**Declaration, Instantiation and Initialization of Java Array**
In Java, you can declare, instantiate, and initialize an array in a single line, as demonstrated below:
int a[]={33,3,4,5};//declaration, instantiation and initialization  

//Java Program to illustrate the use of declaration, instantiation     
//and initialization of Java array in a single line    
public class Main{    
 public static void main(String args[]){    
    //declaration, instantiation and initialization of an array  
    int a[]={33,3,4,5};  
    //traversing array    
    for(int i=0;i<a.length;i++)//length is the property of array    
        System.out.println(a[i]);    
 }  
}  



**For-each Loop for Java Array**
We can also print the Java array using [for-each loop](https://www.tpointtech.com/for-each-loop). The Java for-each loop prints the array elements one by one. It holds an array element in a variable, then executes the body of the loop.

The syntax of the for-each loop is given below:

for(data_type variable:array){  
//body of the loop  
}  
Let's see the example of printing the elements of the Java array using the for-each loop.



//Java Program to print the array elements using for-each loop    
public class Main{    
 public static void main(String args[]){    
    //declaration and initialization of an array  
    int arr[]={33,3,4,5};    
    //traversal of an array using for-each loop    
    for(int i:arr)    
        System.out.println(i);    
 }  
}   





ArrayIndexOutOfBoundsException
In Java, the ArrayIndexOutOfBoundsException is a runtime exception thrown by the Java Virtual Machine (JVM) when attempting to access an invalid index of an array. This exception occurs if the index is negative, equal to the size of the array, or greater than the size of the array while traversing the array.

TestArrayException.java

//Java Program to demonstrate the case of   
//ArrayIndexOutOfBoundsException in a Java Array.  
public class TestArrayException{  
public static void main(String args[]){  
int arr[]={50,60,70,80};  
for(int i=0;i<=arr.length;i++){  
System.out.println(arr[i]);  
}  
}}  


Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: 4
at TestArrayException.main(TestArrayException.java:5)
50
60
70
80


