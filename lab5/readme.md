#C Programs 


##Write a C program to check whether a given number is prime or not.

#include <stdio.h>
int main() {
    int n, i, flag = 0;
    printf("Enter a positive integer: ");
    scanf("%d", &n);
    if (n <= 1) flag = 1;
    for (i = 2; i <= n / 2; i++) {
        if (n % i == 0) {
            flag = 1;
            break;
        }
    }
    if (flag == 0) printf("%d is a prime number\n", n);
    else printf("%d is not a prime number\n", n);
    return 0;
}



##Write a C program to calculate the grade of a student based on marks using if-else-if statements.

#include <stdio.h>
int main() {
    float marks;
    printf("Enter marks (0-100): ");
    scanf("%f", &marks);
    if (marks >= 90) printf("Grade: A+\n");
    else if (marks >= 80) printf("Grade: A\n");
    else if (marks >= 70) printf("Grade: B\n");
    else if (marks >= 60) printf("Grade: C\n");
    else if (marks >= 40) printf("Grade: D\n");
    else printf("Grade: Fail\n");
    return 0;
}



##Write a C program to create a simple calculator using switch-case for addition, subtraction, multiplication and division.

#include <stdio.h>
int main() {
    char op;
    float a, b;
    printf("Enter operator (+, -, *, /): ");
    scanf(" %c", &op);
    printf("Enter two numbers: ");
    scanf("%f %f", &a, &b);
    switch (op) {
        case '+': printf("%.2f + %.2f = %.2f\n", a, b, a + b); break;
        case '-': printf("%.2f - %.2f = %.2f\n", a, b, a - b); break;
        case '*': printf("%.2f * %.2f = %.2f\n", a, b, a * b); break;
        case '/':
            if (b != 0) printf("%.2f / %.2f = %.2f\n", a, b, a / b);
            else printf("Division by zero error\n");
            break;
        default: printf("Invalid operator\n");
    }
    return 0;
}



 ##Write a C program to print numbers from 1 to 50 using a loop, but skip the multiples of 5 using the continue statement.

#include <stdio.h>
int main() {
    for (int i = 1; i <= 50; i++) {
        if (i % 5 == 0) continue;
        printf("%d ", i);
    }
    return 0;
}



##Write a C program to print numbers from 1 to 100 and stop the loop when the number reaches 50 using the break statement.

#include <stdio.h>
int main() {
    for (int i = 1; i <= 100; i++) {
        if (i == 50) break;
        printf("%d ", i);
    }
    return 0;
}



##Write a C program to find the largest and smallest elements in a one-dimensional array.

#include <stdio.h>
int main() {
    int a[50], n, i, max, min;
    printf("Enter number of elements: ");
    scanf("%d", &n);
    printf("Enter %d elements: ", n);
    for (i = 0; i < n; i++) scanf("%d", &a[i]);
    max = min = a[0];
    for (i = 1; i < n; i++) {
        if (a[i] > max) max = a[i];
        if (a[i] < min) min = a[i];
    }
    printf("Largest = %d, Smallest = %d\n", max, min);
    return 0;
}



##Write a C program to find the length of a string and copy one string into another using standard string functions.

#include <stdio.h>
#include <string.h>
int main() {
    char s1[50], s2[50];
    printf("Enter a string: ");
    gets(s1);
    printf("Length = %zu\n", strlen(s1));
    strcpy(s2, s1);
    printf("Copied string = %s\n", s2);
    return 0;
}
