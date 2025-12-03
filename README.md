// NAME: Rihan Akhtar  
// BRANCH: Computer Engineering  
// YEAR: F.E.  
// UIN/ROLL NO: 251P122/44  

#include <stdio.h>

int factorialIterative(int n) {
    int fact = 1;
    for (int i = 1; i <= n; i++) {
        fact = fact * i;
    }
    return fact;
}

int factorialRecursive(int n) {
    if (n == 0 || n == 1)
        return 1;
    else
        return n * factorialRecursive(n - 1);
}

int main() {
    int num;

    printf("Enter a number: ");
    scanf("%d", &num);

    printf("Factorial (Iterative) = %d\n", factorialIterative(num));
    printf("Factorial (Recursive) = %d\n", factorialRecursive(num));

    return 0;
}
