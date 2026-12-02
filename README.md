This is a simple basic calculator program written in C++. It is created for beginners who are learning programming and want to see how basic math works in C++. The program lets you perform four simple math operations: addition, subtraction, multiplication, and division. First, it asks you to enter a number, then choose an operator like plus, minus, star, or slash, and finally enter a second number to get the answer.

It uses double variables so you can work with both whole numbers and decimals. The program also has basic error checks to make sure everything runs smoothly. For example, if you accidentally type a letter instead of a number, or pick an invalid operator, it shows a helpful error message. It also prevents you from dividing by zero, which is not allowed in math. Overall, this project is a great way to practice user input, outputs, conditional statements, and simple switch cases in C++.


# basic-calculator

#include <iostream>
#include <limits>

int main() {
    double num1 = 0.0;
    double num2 = 0.0;
    char op = '+';

    std::cout << "=== Simple Calculator ===\n";
    std::cout << "Enter first number: ";
    if (!(std::cin >> num1)) {
        std::cout << "Invalid number input.\n";
        return 1;
    }

    std::cout << "Enter operator (+, -, *, /): ";
    std::cin >> op;

    std::cout << "Enter second number: ";
    if (!(std::cin >> num2)) {
        std::cout << "Invalid number input.\n";
        return 1;
    }

    switch (op) {
        case '+':
            std::cout << "Result: " << (num1 + num2) << '\n';
            break;
        case '-':
            std::cout << "Result: " << (num1 - num2) << '\n';
            break;
        case '*':
            std::cout << "Result: " << (num1 * num2) << '\n';
            break;
        case '/':
            if (num2 == 0.0) {
                std::cout << "Error: Cannot divide by zero.\n";
                return 1;
            }
            std::cout << "Result: " << (num1 / num2) << '\n';
            break;
        default:
            std::cout << "Invalid operator. Please use +, -, *, or /.\n";
            return 1;
    }

    return 0;
}
