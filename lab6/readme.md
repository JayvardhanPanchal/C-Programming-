#C Programs



##Write a C program to concatenate two strings and compare two strings using standard string library functions.

#include <stdio.h>
#include <string.h>
int main() {
    char s1[100], s2[50];
    printf("Enter first string: ");
    gets(s1);
    printf("Enter second string: ");
    gets(s2);
    if (strcmp(s1, s2) == 0) printf("Strings are equal\n");
    else printf("Strings are not equal\n");
    strcat(s1, s2);
    printf("Concatenated string = %s\n", s1);
    return 0;
}



 ##Write a C program to print the following pattern using nested loops: 

#include <stdio.h>
int main() {
    for (int i = 1; i <= 5; i++) {
        for (int j = 1; j <= i; j++) {
            printf("%d\t", j);
        }
        printf("\n");
    }
    return 0; 
    }



     ##Write a C program to print the following pattern using nested loops: (Centered number pyramid 1 / 2 3 2 / 3 4 5 4 3...)

#include <stdio.h>
int main() {
    int rows = 5;
    for (int i = 1; i <= rows; i++) {
        for (int s = 1; s <= rows - i; s++) printf("  ");
        int num = i;
        for (int j = 1; j <= i; j++) printf("%d ", num++);
        num -= 2;
        for (int j = 1; j < i; j++) printf("%d ", num--);
        printf("\n");
    }
    return 0;
}



##Write a C program to print the following pattern using nested loops: (Inverted full star pyramid 9 stars down to 1 star)

#include <stdio.h>
int main() {
    int rows = 5;
    for (int i = rows; i >= 1; i--) {
        for (int s = 1; s <= rows - i; s++) printf("  ");
        for (int j = 1; j <= (2 * i - 1); j++) printf("* ");
        printf("\n");
    }
    return 0;
}



##Write a C program to add two matrices using two-dimensional arrays.

#include <stdio.h>
int main() {
    int a[10][10], b[10][10], sum[10][10], r, c, i, j;
    printf("Enter rows and columns: ");
    scanf("%d %d", &r, &c);
    printf("Enter Matrix A:\n");
    for (i = 0; i < r; i++)
        for (j = 0; j < c; j++)
            scanf("%d", &a[i][j]);
    printf("Enter Matrix B:\n");
    for (i = 0; i < r; i++)
        for (j = 0; j < c; j++) {
            scanf("%d", &b[i][j]);
            sum[i][j] = a[i][j] + b[i][j];
        }
    printf("Sum Matrix:\n");
    for (i = 0; i < r; i++) {
        for (j = 0; j < c; j++) printf("%d\t", sum[i][j]);
        printf("\n");
    }
    return 0;
}



##Write a C program using a function with arguments and a return value to calculate the sum of two numbers.

#include <stdio.h>
int add(int a, int b);
int main() {
    int x, y;
    printf("Enter two numbers: ");
    scanf("%d %d", &x, &y);
    printf("Sum = %d\n", add(x, y));
    return 0;
}
int add(int a, int b) {
    return a + b;
}



##Write a C program to demonstrate call by value and call by reference by swapping two numbers.

#include <stdio.h>
void swapValue(int a, int b) {
    int temp = a; a = b; b = temp;
}
void swapRef(int *a, int *b) {
    int temp = *a; *a = *b; *b = temp;
}
int main() {
    int x = 10, y = 20;
    swapValue(x, y);
    printf("After Call by Value: x = %d, y = %d\n", x, y);
    swapRef(&x, &y);
    printf("After Call by Reference: x = %d, y = %d\n", x, y);
    return 0;
}



   
