#C Programs


##Write a program to check whether a number is positive or negative or zero.

#include <stdio.h>
int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);
    if (n > 0) printf("Positive\n");
    else if (n < 0) printf("Negative\n");
    else printf("Zero\n");
    return 0;
}




##Write a C program to check whether a number is even or odd using ternary operator.

#include <stdio.h>
int main() {
    int n;
    printf("Enter an integer: ");
    scanf("%d", &n);
    (n % 2 == 0) ? printf("Even\n") : printf("Odd\n");
    return 0;
}




## Write a C program to find the largest number among three numbers.

#include <stdio.h>
int main() {
    int a, b, c;
    printf("Enter three numbers: ");
    scanf("%d %d %d", &a, &b, &c);
    if (a >= b && a >= c) printf("%d is largest\n", a);
    else if (b >= a && b >= c) printf("%d is largest\n", b);
    else printf("%d is largest\n", c);
    return 0;
}


##Write a C program to calculate Fahrenheit to Celsius.

#include <stdio.h>
int main() {
    float f, c;
    printf("Enter temperature in Fahrenheit: ");
    scanf("%f", &f);
    c = (f - 32) * 5.0 / 9.0;
    printf("Celsius = %.2f\n", c);
    return 0;
}





