
#include <iostream>
using namespace std;

int main() {

    int i; // Declared outside so it can be used after the loop
    
    for (i = 0; i < 5; i++) {
        cout << i << " "; // Use << instead of +
    }
    
    cout << i; // Prints 5
    return 0;
}
