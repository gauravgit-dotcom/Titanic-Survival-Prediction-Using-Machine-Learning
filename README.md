                DSA ROADMAP
                     │
    ┌────────────────┼────────────────┐
    │                │                │
 ARRAYS           STRINGS         LINKED LIST
    │                │                │
    │          String to Array    ┌────┼────┐
    │                             │    │    │
    │                           SLL  DLL  CLL
    │
    ├────────────── STACK
    │                  │
    │             Monotonic Stack
    │
    ├────────────── QUEUE
    │
    ├────────── PRIORITY QUEUE
    │                  │
    │             ┌────┴────┐
    │             │         │
    │          MIN HEAP  MAX HEAP
    │
    ├────────────── TREES
    │                  │
    │       ┌──────────┼──────────┐
    │       │          │          │
    │   Binary Tree   BST       AVL Tree
    │                  │
    │             Red-Black Tree
    │
    ├────────────── GRAPHS
    │                  │
    │          ┌───────┴───────┐
    │          │               │
    │         BFS             DFS
    │          │               │
    │        Queue        ┌────┴────┐
    │                     │         │
    │                 Recursion   Stack
    │
    ├────────── DYNAMIC PROGRAMMING
    │
    └────────── BACKTRACKING





#include <iostream>
#include <string>
using namespace std;

int main() {

    string amazon;;
   
    

    // Reverse the string
    cout << "Reversed string: ";

    for (int i = amazon.length() - 1; i >= 0; i--) {
        cout << amazon[i];
    }

    // Print vowels
    cout << "\nVowels: ";

    for (int i = 0; i < amazon.length(); i++) {

        if (amazon[i] == 'a' || amazon[i] == 'e' ||
            amazon[i] == 'i' || amazon[i] == 'o' ||
            amazon[i] == 'u' || amazon[i] == 'A' ||
            amazon[i] == 'E' || amazon[i] == 'I' ||
            amazon[i] == 'O' || amazon[i] == 'U') {

            cout << amazon[i] << " ";
        }
    }

    return 0;
    
}

#include<iostream>
using namespace std;

int main(){
    int n;
    cin >> n;

    for(int i = 0; i < n; i++){
        for(int j = 0; j <= i; j++){
            cout << "* ";
        }
        cout << endl;
    }
}




















