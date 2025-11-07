# final-lab-exercise-2

#include <iostream>
using namespace std;

int main() {
    // Declare and initialize array
    double sales[] = {12.25, 32.50, 16.90, 23.00, 45.68};

    // Calculate the number of elements
    int size = sizeof(sales) / sizeof(sales[0]);

    // Display all elements
    cout << "Sales values: ";
    for (int i = 0; i < size; i++) {
        cout << sales[i] << " ";
    }

    // Calculate and display average
    double sum = 0;
    for (int i = 0; i < size; i++) {
        sum += sales[i];
    }
    double average = sum / size;
    cout << "\nAverage sales = " << average << endl;

    return 0;
}
