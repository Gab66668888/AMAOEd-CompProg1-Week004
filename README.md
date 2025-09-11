# AMAOEd-CompProg1-Week004

#include <iostream>

int main() {
    int temperature = 25;
    bool isRaining = false;

    // 1. The 'if' statement
    if (temperature > 20) {
        std::cout << "It's a warm day." << std::endl;
    }

    // 2. The 'if-else' statement
    if (isRaining) {
        std::cout << "Bring an umbrella." << std::endl;
    } else {
        std::cout << "You don't need an umbrella." << std::endl;
    }

    // 3. The 'if-else if-else' statement
    int hour = 14; // 2 PM
    if (hour < 12) {
        std::cout << "Good morning!" << std::endl;
    } else if (hour < 18) {
        std::cout << "Good afternoon!" << std::endl;
    } else {
        std::cout << "Good evening!" << std::endl;
    }

    return 0;
}

