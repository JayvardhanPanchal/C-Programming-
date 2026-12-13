#C Programs##Write a C program to find the GCD (Greatest Common Divisor) of two numbers.

#include <stdio.h>
int main() {
    int a, b, i, gcd;
    printf("Enter two positive integers: ");
    scanf("%d %d", &a, &b);
    for (i = 1; i <= a && i <= b; i++) {
        if (a % i == 0 && b % i == 0)
            gcd = i;
    }
    printf("GCD = %d\n", gcd);
    return 0;
}




##Write a C program to find the LCM (Least Common Multiple) of two numbers.

#include <stdio.h>
int main() {
    int a, b, i, gcd, lcm;
    printf("Enter two positive integers: ");
    scanf("%d %d", &a, &b);
    for (i = 1; i <= a && i <= b; i++) {
        if (a % i == 0 && b % i == 0)
            gcd = i;
    }
    lcm = (a * b) / gcd;
    printf("LCM = %d\n", lcm);
    return 0;
}



##Write a C program to calculate sum of natural numbers.

#include <stdio.h>
int main() {
    int n, i, sum = 0;
    printf("Enter a positive integer: ");
    scanf("%d", &n);
    for (i = 1; i <= n; i++) {
        sum += i;
    }
    printf("Sum = %d\n", sum);
    return 0;
}




##Write a C program to check whether a number is a palindrome or not.

#include <stdio.h>
int main() {
    int n, temp, rem, rev = 0;
    printf("Enter an integer: ");
    scanf("%d", &n);
    temp = n;
    while (temp > 0) {
        rem = temp % 10;
        rev = rev * 10 + rem;
        temp /= 10;
    }
    if (rev == n)
        printf("%d is a palindrome\n", n);
    else
        printf("%d is not a palindrome\n", n);
    return 0;
}





##Write a C program to check given number is an Armstrong or not.

#include <stdio.h>
int main() {
    int n, temp, rem, sum = 0;
    printf("Enter a 3-digit integer: ");
    scanf("%d", &n);
    temp = n;
    while (temp > 0) {
        rem = temp % 10;
        sum += rem * rem * rem;
        temp /= 10;
    }
    if (sum == n)
        printf("%d is an Armstrong number\n", n);
    else
        printf("%d is not an Armstrong number\n", n);
    return 0;
}





Write a C program to calculate sum of natural numbers.
