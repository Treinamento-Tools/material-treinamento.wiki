```java

import java.io.*;
import java.util.*;
import java.text.*;
import java.math.*;
import java.util.regex.*;

public class Solution {
    
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int t = in.nextInt();
        for(int a0 = 0; a0 < t; a0++){
            final String s = in.next();
            final Stack<Character> stack = new Stack<>();
            boolean unbalanced = false;
            for(char c : s.toCharArray()) {
                switch(c) {
                    case '}': if(stack.contains('{')) { 
                            stack.pop(); 
                        } else {
                            unbalanced = true;
                        }
                    break;
                    case ')': if(stack.contains('(')) { 
                            stack.pop(); 
                        } else {
                            unbalanced = true;
                        }
                    break; 
                    case ']': if(stack.contains('[')) { 
                            stack.pop(); 
                        } else {
                            unbalanced = true;
                        }
                    break; 
                    default :  {
                        stack.push(c);
                    }
                }
            }
            if(stack.isEmpty() && !unbalanced) {
                System.out.println("YES");
            } else {
                System.out.println("NO");
            }
            
        }
    }
}


```