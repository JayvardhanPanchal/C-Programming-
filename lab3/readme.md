#C Programs


##Write a C program to calculate area and perimeter of rectangle.

#include <stdio.h>
int main() {
    float l, b;
    printf("Enter length and breadth: ");
    scanf("%f %f", &l, &b);
    printf("Area = %.2f\n", l * b);
    printf("Perimeter = %.2f\n", 2 * (l + b));
    return 0;
}




##Write a C program to check whether a character is an alphabet or not.

#include <stdio.h>
int main() {
    char ch;
    printf("Enter a character: ");
    scanf(" %c", &ch);
    if ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z'))
        printf("%c is an alphabet\n", ch);
    else
        printf("%c is not an alphabet\n", ch);
    return 0;
}



##Write a C program to swap two numbers without using third variable.

#include <stdio.h>
int main() {
    int a, b;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);
    a = a + b;
    b = a - b;
    a = a - b;
    printf("After swap: a = %d, b = %d\n", a, b);
    return 0;
}




##Write a C program to swap two numbers with using third variable.

#include <stdio.h>
int main() {
    int a, b, temp;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);
    temp = a;
    a = b;
    b = temp;
    printf("After swap: a = %d, b = %d\n", a, b);
    return 0;
}




##Write a C program to find factorial of given number.

#include <stdio.h>
int main() {
    int n, i;
    long long fact = 1;
    printf("Enter a positive integer: ");
    scanf("%d", &n);
    for (i = 1; i <= n; i++) {
        fact *= i;
    }
    printf("Factorial = %lld\n", fact);
    return 0;
}




 ##Write a C program to display Fibonacci series.
 
 #include <stdio.h>
int main() {
    int n, a = 0, b = 1, next, i;
    printf("Enter number of terms: ");
    scanf("%d", &n);
    for (i = 1; i <= n; i++) {
        printf("%d ", a);
        next = a + b;
        a = b;
        b = next;
    }
    return 0;
}







