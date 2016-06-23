```java

import java.io.*;
import java.util.*;
import java.text.*;
import java.math.*;
import java.util.regex.*;

public class Solution {

    public static void main(String[] args) {
        
        // try-with-resources [1] 
        try(Scanner scan = new Scanner(System.in)) {
            int x = scan.nextInt();
            int y = scan.nextInt();
      
            System.out.println(x / y);
            
        } catch (java.util.InputMismatchException e) {
            // ?? wtf ?? 
            System.out.println(e.getClass().getName());
        } catch (java.lang.ArithmeticException e) {
            System.out.println(e);
        } catch (java.lang.Exception e) {
            System.out.println(e);
        } 
                
    }
}

```