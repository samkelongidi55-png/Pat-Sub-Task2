# Pat-Sub-Task2#include <iostream>
using namespace std;

int main() {
    int firstTemp, secondTemp, thirdTemp;

    // Input three temperature readings
    cout << "Enter the first temperature reading: ";
    cin >> firstTemp;

    cout << "Enter the second temperature reading: ";
    cin >> secondTemp;

    // Check second reading compared to first
    if ((secondTemp - firstTemp) > 50) {
        cout << "Reduce fryer heat before taking the third reading." << endl;
    }
    else if ((secondTemp - firstTemp) < 10) {
        cout << "Increase the Fryer heat before taking the third reading." << endl;
    }

    cout << "Enter the third temperature reading: ";
    cin >> thirdTemp;

    // Check if third reading is within frying range
    if (thirdTemp >= 150 && thirdTemp <= 190) {
        cout << "You may start frying the Magwinyas." << endl;
    } else {
        cout << "Oil is not ready for frying!" << endl;
    }

    return 0;
}
