
**Introduction**

In Java, a String is an object that represents a sequence of characters. Strings are widely used to store and manipulate text, such as names, messages, addresses, and other textual information.

The String class belongs to the java.lang package, which is automatically available in Java programs. Understanding Strings is important for beginners, students, and developers preparing for Java interviews.

This article covers common [Java String FAQs](https://www.tpointtech.com/java-string-faqs) with simple explanations and code examples.

**1. What Is a String in Java?**

A String in Java is an object that represents a sequence of characters. It can be created using a string literal or the new keyword.

Example:

public class Main {
    public static void main(String[] args) {
        String name = "Java";
        System.out.println(name);
    }
}

Output:

Java

In this example, the variable name stores the string "Java".

**2. How Many Objects Are Created in This Code?**

String s1 = "Java";
String s2 = "Java";

Normally, only one String Constant Pool object is used for the identical literal "Java" in this example, assuming it was not already present. Both variables refer to the same pooled String object.

**3. What Is the Difference Between equals() and ==?**

The equals() method compares the content of two strings, whereas the == operator compares their object references.

Example:

String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1.equals(s2));
System.out.println(s1 == s2);

Output:

true
false

Both strings contain the same text, but they are separate objects.

**4. Is the String Class Final in Java?**

Yes, the String class is declared final. This means that another class cannot extend it.

The final declaration also helps maintain the predictable behaviour of String objects.

**5. Why Are Strings Immutable in Java?**

Strings are immutable, which means their contents cannot be changed after the objects are created. Operations such as concatenation and replacement return a resulting String rather than modifying the original String object.

Immutability helps with security, safe sharing between threads, and efficient reuse of string literals.

Example:

String text = "Hello";
text.concat(" Java");

System.out.println(text);

Output:

Hello

The result of concat() was not assigned back to text, so the original variable still refers to "Hello".

**6. How Can We Reverse a String in Java?**

You can reverse a String using the StringBuilder class and its reverse() method.

Example:

public class Main {
    public static void main(String[] args) {
        String text = "Java";
        String reversed = new StringBuilder(text).reverse().toString();

        System.out.println(reversed);
    }
}

Output:

avaJ

**7. How Can We Check Whether a String Is a Palindrome?**

A palindrome is a word or sequence that reads the same forward and backward.

Example:

public class Main {
    public static void main(String[] args) {
        String text = "madam";
        String reversed = new StringBuilder(text).reverse().toString();

        if (text.equals(reversed)) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not a palindrome");
        }
    }
}

Output:

Palindrome

This example checks the exact characters, including their case and spacing.

**8. What Does the intern() Method Do in Java?**

The intern() method returns the canonical String representation from the String Constant Pool. If an equal string is already pooled, that pooled reference is returned.

Example:

String s1 = new String("Java");
String s2 = s1.intern();

System.out.println(s2);

Output:

Java

**9. How Can We Convert a String to an Integer?**

Use Integer.parseInt() to convert a String containing a valid integer into a primitive int.

Example:

String number = "100";
int value = Integer.parseInt(number);

System.out.println(value + 20);

Output:

120

If the input does not represent a valid integer, the method throws a NumberFormatException.

**10. How Can We Convert an Integer to a String?**

You can use String.valueOf() or Integer.toString().

Example:

int number = 100;
String text = String.valueOf(number);

System.out.println(text + " Java");

Output:

100 Java

The integer is converted to text, so the + operator performs concatenation.

**11. How Can We Remove Whitespace from a String?**

The trim() method removes leading and trailing characters whose values are at or below the traditional ASCII space character. The strip() method, available since Java 11, removes leading and trailing Unicode whitespace.

Example:

String text = "  Java Programming  ";
System.out.println(text.trim());

Output:

Java Programming

To remove whitespace throughout a string, a suitable method such as replaceAll() can be used, depending on the required definition of whitespace.

**12. How Can We Find the Length of a String?**

The length() method returns the number of UTF-16 code units in a String.

Example:

String text = "Hello";
System.out.println(text.length());

Output:

5

For basic English text, this usually matches the number of visible characters. Some Unicode characters require more than one UTF-16 code unit.

**13. How Can We Compare Strings Without Considering Case?**

Use equalsIgnoreCase() to compare two strings while ignoring case differences.

Example:

String s1 = "JAVA";
String s2 = "java";

System.out.println(s1.equalsIgnoreCase(s2));

Output:

true

**14. How Can We Replace a Character or Word in a String?**

The replace() method replaces occurrences of a specified character or literal character sequence.

Example:

String text = "Java is easy";
String result = text.replace("easy", "powerful");

System.out.println(result);

Output:

Java is powerful

**15. How Can We Split a String in Java?**

The split() method divides a String into an array using a regular expression as the delimiter.

Example:

String languages = "Java,Python,C++";
String[] result = languages.split(",");

for (String language : result) {
    System.out.println(language);
}

Output:

Java
Python
C++

Remember that some characters have special meanings in regular expressions and may need escaping.

**Conclusion**

Java Strings are fundamental to handling text in Java applications. Understanding String creation, immutability, the String Constant Pool, comparison methods, and common operations helps developers write clear and reliable programs.

Practising these frequently asked questions can also help students prepare for Java examinations and technical interviews.

