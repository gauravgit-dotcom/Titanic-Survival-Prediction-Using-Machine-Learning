
#include <bits/stdc++.h>
using namespace std;

class B;

class A {
    int x = 10;

    friend void maximum(A, B);
};

class B {
    int y = 20;

    friend void maximum(A, B);
};

void maximum(A a, B b) {
    if (a.x > b.y)
        cout << a.x;
    else
        cout << b.y;
}

int main() {
    A obj1;
    B obj2;

    maximum(obj1, obj2);

    return 0;
}






