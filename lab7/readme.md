#C Programs

## Write a C program to find the factorial of a number using recursion.
c
#include <stdio.h>
long long fact(int n) {
    if (n == 0 || n == 1) return 1;
    return n * fact(n - 1);
}
int main() {
    int n;
    printf("Enter a positive integer: ");
    scanf("%d", &n);
    printf("Factorial = %lld\n", fact(n));
    return 0;
}


 ##Write a C program to demonstrate the use of the exit() function with a suitable condition.
c
#include <stdio.h>
#include <stdlib.h>
int main() {
    int age;
    printf("Enter your age: ");
    scanf("%d", &age);
    if (age < 0) {
        printf("Invalid age! Terminating program.\n");
        exit(0);
    }



    ##Write a C program to swap two numbers using pointers and display their values before and after swapping.
c
#include <stdio.h>
int main() {
    int a, b, temp, *p1, *p2;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);
    p1 = &a;
    p2 = &b;
    printf("Before swap: a = %d, b = %d\n", a, b);
    temp = *p1;
    *p1 = *p2;
    *p2 = temp;
    printf("After swap: a = %d, b = %d\n", a, b);
    return 0;
}



##Write a C program using a structure to store and display the details of a student, including name, roll number and marks.
c
#include <stdio.h>
struct Student {
    char name[50];
    int roll;
    float marks;
};
int main() {
    struct Student s;
    printf("Enter name, roll number and marks: ");
    scanf("%s %d %f", s.name, &s.roll, &s.marks);
    printf("Name: %s\nRoll No: %d\nMarks: %.2f\n", s.name, s.roll, s.marks);
    return 0;
}



##Write a C program using an array of structures to store the details of 5 employees and display the details of an employee based on a given condition.

#include <stdio.h>
struct Employee {
    int id;
    char name[50];
    float salary;
};
int main() {
    struct Employee emp[5];
    for (int i = 0; i < 5; i++) {
        printf("Enter ID, Name, Salary for Employee %d: ", i + 1);
        scanf("%d %s %f", &emp[i].id, emp[i].name, &emp[i].salary);
    }
    printf("Employees with Salary > 50000:\n");
    for (int i = 0; i < 5; i++) {
        if (emp[i].salary > 50000) {
            printf("ID: %d, Name: %s, Salary: %.2f\n", emp[i].id, emp[i].name, emp[i].salary);
        }
        }
    return 0;
}



##Write a C program to demonstrate the use of a union and display its members.
c
#include <stdio.h>
union Data {
    int id;
    float score;
};
int main() {
    union Data d;
    d.id = 101;
    printf("ID = %d\n", d.id);
    d.score = 95.5;
    printf("Score = %.2f\n", d.score);
    return 0;
}
    printf("Your age is %d\n", age);
    return 0;
}
