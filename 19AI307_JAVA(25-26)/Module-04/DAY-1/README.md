Chiiradeep
19AI307_ODD-25-26-
Repository navigation
Code
Pull requests
Agents
Actions
Projects
Security and quality
Insights
You’re making changes in a project you don’t have write access to. Submitting a change will write it to a new branch in your fork Nithish0605/19AI307_ODD-25-26-, so you can send a pull request.
19AI307_ODD-25-26-/19AI307_JAVA(25-26)/Module-04/DAY-1
/
README.md
in
main

Edit

Preview
Indent mode

Spaces
Indent size

2
Line wrap mode

Soft wrap
Editing README.md file contents
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
# Ex.No:4(A) EXCEPTION HANDLING

## QUESTION:
If an Integer object is set to null, and you attempt to call .toString() on it, what happens? How can you prevent your code from throwing an exception in such cases?

## AIM:
To write a Java program to demonstrate the behavior of a null Integer wrapper object when calling the toString() method and handle the NullPointerException using exception handling.

## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a Scanner object.
4. Read an integer value from the user and store it in an Integer wrapper object.
5. Use a try block to perform the following operations:
   - If the value of the Integer object is 0, assign null to it.
   - Call the toString() method on the Integer object.
   - Display the converted string value.
6. If the object is null, calling toString() throws a NullPointerException.
7. Catch the exception using a catch block.
8. Display the message "Null Integer" when the exception occurs.
9. Stop the program





## PROGRAM:
 ```
/*
Program to implement a Exception Handling using Java
Developed by:  NITHISHS S
RegisterNumber: 212224240105

import java.util.*;
class prog{
    public static void main(String[] args){
        Scanner sc = new Scanner (System.in);
        try{
            Integer a =sc.nextInt();
            if(a==0){
                a=null;
            }
            System.out.println(a.toString());
            }catch(NullPointerException e){
                System.out.println("Null Integer");
            }
    }
}
*/
```


## OUTPUT:


<img width="904" height="453" alt="image" src="https://github.com/user-attachments/assets/96c0e3c5-cee1-4474-9e70-82d6c1f5c40f" />
Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
No file chosen
Attach files by dragging & dropping, selecting or pasting them.
