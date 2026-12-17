#include <iostream>
using namespace std;

#define SIZE 5

int queue[SIZE];
int front = -1;
int rear = -1;

void insert(int value)
{
    if (rear == SIZE - 1)
    {
        cout << "Queue is full";
    }
    else
    {
        if (front == -1)
        {
            front = 0;
        }

        rear++;
        queue[rear] = value;
        cout << value << " inserted\n";
    }
}

void delete()
{
    if (front == -1)
    {
        cout << "Queue is Empty";
    }
    else
    {
        cout << "Deleted element: "
             << queue[front] << endl;
        front++;
    }
}

void display()
{
    if (front == -1 || front > rear)
    {
        cout << "Queue is empty";
    }
    else
    {
        cout << "Queue elements:";

        for (int i = front; i <= rear; i++)
        {
            cout << queue[i] << " ";
        }
    }
}

int main()
{
    int choice;

    do
    {
        cout << "Queue MENU";
        cout << "\n1. INSERT";
        cout << "\n2. DELETE";
        cout << "\n3. DISPLAY";
        cout << "\n4. EXIT";
        cout << "\nEnter the choice: ";

        cin >> choice;

        switch (choice)
        {
            case 1:
                insert();
                break;

            case 2:
                delete();
                break;

            case 3:
                display();
                break;

            case 4:
                exit(0);
                break;

            default:
                cout << "Invalid";
        }

    } while (choice != 4);

    return 0;
}
