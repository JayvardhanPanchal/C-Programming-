#4 C programs

##Write a program to add two numbers that accept numbers from the user console

#include <stdio.h>
int main() {
    int a, b, sum;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);
    sum = a + b;
    printf("Sum = %d\n", sum);
    return 0;
}




##Write a program that prints the ASCII values of the characters ‘H’ and ‘f’.

#include <stdio.h>
int main() {
    char c1 = 'H', c2 = 'f';
    printf("ASCII of %c = %d\n", c1, c1);
    printf("ASCII of %c = %d\n", c2, c2);
    return 0;
}



##Write a C program that accepts the salary and age from the user and displays the same on the screen as output.


#include <stdio.h>
int main() {
    int age;
    float salary;
    printf("Enter age and salary: ");
    scanf("%d %f", &age, &salary);
    printf("Age = %d, Salary = %.2f\n", age, salary);
    return 0;
}



##Write a C program to find the size of int, float, double and char.

#include <stdio.h>
int main() {
    printf("Size of int = %zu bytes\n", sizeof(int));
    printf("Size of float = %zu bytes\n", sizeof(float));
    printf("Size of double = %zu bytes\n", sizeof(double));
    printf("Size of char = %zu byte\n", sizeof(char));
    return 0;
}
