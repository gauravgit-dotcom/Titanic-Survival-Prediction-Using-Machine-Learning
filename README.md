# Titanic-Survival-Prediction-Using-Machine-Learning
Let's see
#include <iostream>
using namespace std;

struct CLL
{
    int data;
    CLL* next;
};

int main()
{
    int n;
    cout << "Enter the number of nodes: ";
    cin >> n;

    CLL* head = NULL;
    CLL* last = NULL;
    CLL* temp;

    // Create the circular linked list
    for (int i = 1; i <= n; i++)
    {
        CLL* node = new CLL;

        cout << "Enter the node data: ";
        cin >> node->data;

        node->next = NULL;

        if (head == NULL)
        {
            head = node;
            last = node;
        }
        else
        {
            last->next = node;
            last = node;
        }

        last->next = head;
    }

    // Display the circular linked list
    if (head != NULL)
    {
        temp = head;

        do
        {
            cout << temp->data << " -> ";
            temp = temp->next;
        }
        while (temp != head);

        cout << "Back to head";
    }

    return 0;
}#include <iostream>
using namespace std;

struct CLL
{
    int data;
    CLL* next;
};

int main()
{
    int n;
    cout << "Enter the number of nodes: ";
    cin >> n;

    CLL* head = NULL;
    CLL* last = NULL;
    CLL* temp;

    // Create the circular linked list
    for (int i = 1; i <= n; i++)
    {
        CLL* node = new CLL;

        cout << "Enter the node data: ";
        cin >> node->data;

        node->next = NULL;

        if (head == NULL)
        {
            head = node;
            last = node;
        }
        else
        {
            last->next = node;
            last = node;
        }

        last->next = head;
    }

    // Display the circular linked list
    if (head != NULL)
    {
        temp = head;

        do
        {
            cout << temp->data << " -> ";
            temp = temp->next;
        }
        while (temp != head);

        cout << "Back to head";
    }

    return 0;
}
