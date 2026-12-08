# Recursion Basic

```c++
// Recursion

#include <bits/stdc++.h>
using namespace std;

void printForward(int n) {
    if (n == 0) {
        return;
    }
    printForward(n-1);
    cout << n << " ";
}

void printBackward(int n) {
    if (n == 0) {
        return;
    }
    cout << n << " ";
    printBackward(n-1);
}

int sumOfNNumbers(int n) {
    if (n == 1) {
        return 1;
    }
    return n + sumOfNNumbers(n-1);
}

int sumOfSquaresOfNNumbers(int n) {
    if (n == 1) {
        return 1;
    }
    return (n*n) + sumOfSquaresOfNNumbers(n-1);
}

int powerOfTwo(int n) {
    if (n == 1) {
        return 2;
    }
    return 2 * powerOfTwo(n-1);
}

int factorial(int n) {
    if (n == 0 || n == 1) {
        return 1;
    }
    return n * factorial(n-1);
}

int fibonacci(int n) {
    if (n == 0 || n == 1) {
        return 1;
    }
    return fibonacci(n-1) + fibonacci(n-2);
}

int GCD(int n1, int n2) {
    if (n2 == 0) {
        return n1;
    }
    return GCD(n2, n1%n2);
}


int main()
{
    cout << "Forward Count: ";
    printForward(10);
    cout << endl;

    cout << "Backward Count: ";
    printBackward(10);
    cout << endl;

    cout << "Fibonacci: " << fibonacci(10) << endl;

    cout << "Factorial: " << factorial(10) << endl;

    cout << "Sum of N numbers: " << sumOfNNumbers(10) << endl;

    cout << "Power of 2: " << powerOfTwo(5) << endl;

    cout << "Sum of squares of N numbers: " << sumOfSquaresOfNNumbers(5) << endl;

    cout << "GCD: " << GCD(18, 48) << endl;

    return 0;
}

 
```
