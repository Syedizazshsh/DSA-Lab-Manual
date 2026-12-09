Week # 01
Abstract Data Type
Question # 01
Write a C++ Program:
Create a class named Number List that implements an Abstract Data Type (ADT) for 
storing numbers. The program should securely hide the internal array storage using 
private access, provide public interface functions to insert numbers and print the last 
element, and demonstrate user interaction inside the main() function.
• Hide implementation details from the user.
• Provide clean public functions: insert() and print Last().
• Demonstrate how user requests interaction without knowing background code.
## Code

```cpp
#include <iostream>
using namespace std;

class NumberList {
private:
    int arr[100];
    int size;
public:
    NumberList() {
        size = 0;
    }
    void insert(int num) {
        if (size < 100) {
            arr[size] = num;
            size++;
        }
    }
    void printLast() {
        if (size == 0) {
            cout << "List is empty!" << endl;
        } else {
            cout << "Last Element: " << arr[size - 1] << endl;
        }
    }
};

int main() {
    NumberList list;
    int n, num;
    cout << "How many numbers do you want to enter? ";
    cin >> n;
    for (int i = 0; i < n; i++) {
        cout << "Enter number " << i + 1 << ": ";
        cin >> num;
        list.insert(num);
    }
    list.printLast();
    return 0;
}
## Outpu
![Output](IMG_20261210_005006.png)
