**1.) Why is Java called the "Platform Independent Programming Language"?**

**Answer:** _Java called the "Platform Independent Programming Language" because Java have a virtual machine in each os. When you write java code this virtual machine will make the program can run java in every platform. You do not need to edit anything._

**2.) What is the difference between JDK and JRE?**

**Answer:** _JDK or Java Development Kit is a compiler for developer, for java development.But, JRE or Java Runtime Environment is the environment to run Java Language cannot developed._

**3.) What are the primitive data types supported by Java? What is "Autoboxing and Unboxing"?**

**Answer:** _The primitive data types are the ordinary data that the program provide for user for example int, double, float, char, etc. "Autoboxing" is an automate change the primitive data types. For example the data to use with List will be an object only but we have "1", and "1" is a primitive so, if we want to add "1" to the list we have to change from primitive to object before we add "1" to the list,But Autoboxing we no need to do like this we use list.add(1) the java will auto change to object. "Unboxing" is when we called data from list, the data will change back to the original type for example we called "1" from list and "1" that we got is not an object but is a primitive types._


**4.) What does the "static" keyword as seen in "public static void main(String[] args)" mean?**

**Answer:** _The "static" keyword is the method in the class, after we compile the class we can called it and used is and no need to build any object._  

**5.) Why can't you access "non-static variables" in the "static" context?**

**Answer:** _The static method is a method that we can use after compile the class. If we use the non-static variables in the static method it will invalid._ 

**6.) What is a constructor? What does a "default constructor" look like?**

**Answer:** _The constructor is the automate method when we want to create an object. The default constructor is when we write java code and we didn't set the constructor, java will auto generate the default constructor for example we write int x and int y but we didn't set the constructor java will generate the default constructor by int x = 0 and int y = 0 ._

**7.) What is the difference between String s1 = new String("CSC105"); and String s2 = "CSC105";?**

**Answer:** _The limitation of String is immutable that's mean the message in String cannot change. In String s1 and String s2 are difference object so, it will difference._ 

**8.) What is the difference between the "==" operator and the "equals" method?**

**Answer:** _The "==" operator is mean we compare with address for example from 7.) s1 == s2 that is false. But, the "equals" is mean we compare with value for example 7.) s1.equals(s2) that is true._

**9.) What is the difference between the "String","StringBuilder", and "StrigBuffer" classes?**

**Answer:** _The "String" is immutable. We cannot edit data. But, StringBuilder and StringBuffer are mutable that's mean we can edit the data.There is similar method. Java work as thread they separate the process to work but a bit difference between StringBuilder and StringBuffer. The "StringBuffer" have the thread safe to prevent when the process work duplicate for example thread A are working thread B cannot interrupt.Advantage is we will get the reliable data. Disadvantage is the process work slowly. The "StringBuilder" no safe thread, thread A and thread B can work at the same time. Advantage is work process will fast. Disadvantage is sometime will get the wrong data._

**10.) What is the difference between the "final" keyword and the "finally" keyword?**

**Answer:** _The "final" if used in variable it's will constant. If used in method, we cannot override. The "finally" used for try, catch that's mean every time we work done we have to do the finally to find an error or exceptions._

**11.) What are Java's "enum" classes?**

**Answer:** _"enum" is the variable to keep the data as a set. In a set have a group of element for example a group of color red = 1, blue = 2, green = 3, etc._

**12.) What are the basic "interfaces" of the Java Collections Framework(JCF)?**

**Answer:** _The basic interface is a method that another class can implement for example add, remove, isEmpty, contain, etc._
