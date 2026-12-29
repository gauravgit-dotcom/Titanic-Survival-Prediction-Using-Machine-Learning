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

#include <iostream>
#include <string>
#include <vector>

using namespace std;

void solve() {
    string S;
    if (!(cin >> S)) return;
    int N = S.length();
    if (N < 2) {
        cout << 0 << "\n";
        return;
    }
    
    // Frequency array of size 676 (26 * 26 possible character pairs)
    vector<int> freq(676, 0);
    for (int i = 0; i < N - 1; i++) {
        int code = (S[i] - 'a') * 26 + (S[i + 1] - 'a');
        freq[code]++;
    }
    
    int count = 0;
    for (int i = 0; i < 676; i++) {
        if (freq[i] > 1) {
            count++;
        }
    }
    cout << count << "\n";
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    solve();
    return 0;
}










