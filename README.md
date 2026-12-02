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
