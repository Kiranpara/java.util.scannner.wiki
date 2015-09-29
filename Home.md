## 1-Java.util.scanner:
 Java.util.scanner class is a simple text scanner which can parse primitive type and string using regular expression.
## Following are important points about scanner.

  1-A scanner breaks its input into token using a delimiter pattern,which by default matches whit space.
  2-A scanning operation may block waiting for input.
  3-A scanner is not safe for multi threaded use without external synchronization.
### Class declaration
Following is the declaration for java.util.scanner class:
public final class scanner extends object implements iterator<String>
 ## Class methods
delimiter()
has Next()
next Int()
nextInt(int radix)
nextLine()
nextshort(int radix)
radix()
reset()
skip(String pattern)
useDelimiter(Pattern pattern)
useDelimiter(String pattern)
useRadix(int radix)
## There are many classes used in java for console input.
 1-lang
 2-math
 3-applet
 4-awt
 5-sql
 6-io
## 1- Java.lang:
It contain classes that are fundamental to the design of the java programming language.

## 2-Java.io:
It contain classes which provide the facility for system input and out put through data streams, serialization and the file system.

## 3-Java.math:
It contain classes which facilitate to perform mathematical operations like one of its class BitInteger contain methods likegcd,pow,subtract,mod,abs etc that makes programming more easier.

## 4-Java.awt:
It contains all classes for creating user interfaces and for painting graphics and images Some of its classes are :

Graphics
## 5-Java .applet:
It contains all of the classes necessary to create an applet and the classes an applet uses to communicate with its applet context.


## Class Methods:

  ###Some methods of this class are:
      
  *Static double abs (double a).
  *Static float abs(float a).
  *Static int abs(int a).
  *Static long abs(long a).
  *Static double acos (double a).
  *Static double asin (double a).
  *Static double atan (double a)
  *Static double atan2 (double y , double x).
  *Static double cbrt (double a).
  *Static double ceil (double a).
  *Static double copysign (double magnitude , double sign).
  *Static double cos (double a).
  *Static double cosh (double x).
  *Static double exp (double x).
  *Static double expm (double x).
  *Static double floor (double a).
  *Static int getExponent (double d).
  *Static int getExponent (float f).
  *Static double hypot (double x, double y).
  *Static double log (double a).
  *Static double log10 (double a).
  *Static double log1p (double x).
  *Static double max (double a , double b).
  *Static double random().
  *Static long max (int a, int b).
  *Static int max (int a, int b).
  *Static float min (float a, float b).
  *Static int min (int fa , int b).
  *Static double min (double a , double b).

## What is Garbage Collector ?

The garbage collector is a program which runs on the Java virtual Machine which get rid of objects which are not being used by a Java application anymore. It is a form of automatic management.

The garbage collector looks for objects which are not being used anymore and get rid of them, freeing up the memory so other new objects can use that piece of memory.

Automatic memory schema like garbage collection makes it so that programmer does not have to worry so much about memory management issues, so he or she can focus more on developing the application they need to development.
