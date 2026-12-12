


#include <iostream>
using namespace std;

// Structure of a node in the circular linked list
class Node {
public:
    int data;
    Node *next;

    Node(int val)
    {
        data = val;
        next = nullptr;
    }
};

// Function to find the surviving soldier
int find(int n)
{
    // If there is only one soldier
    if (n == 1)
        return 1;

    // Create the first node
    Node *last = new Node(1);
    last->next = last;

    // Create the remaining nodes and form
    // a circular linked list
    for (int i = 2; i <= n; i++)
    {
        Node *temp = new Node(i);
        temp->next = last->next;
        last->next = temp;
        last = temp;
    }

    // Start from the first soldier
    Node *curr = last->next;

    // Continue until only one soldier remains
    while (curr->next != curr)
    {
        // Soldier to be eliminated
        Node *victim = curr->next;

        // Remove the victim from the circle
        curr->next = victim->next;
        delete victim;

        // Pass the sword to the next alive soldier
        curr = curr->next;
    }

    // Store the surviving soldier
    int survivor = curr->data;
    delete curr;

    return survivor;
}

// Driver code
int main()
{
    int n = 5;
    cout << find(n) << endl;

    return 0;
}

