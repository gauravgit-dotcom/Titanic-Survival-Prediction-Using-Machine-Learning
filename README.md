#include <iostream> #include <string> using namespace std;
class Person { protected:
string name;
public:
Person(string n) : name(n) { cout << "Person ctor\n"; } void intro() const { cout << "I am " << name << '\n'; } ~Person() { cout << "Person dtor\n"; }
};
class Student : public Person { // Student IS-A Person int roll;
public:
Student(string n, int r) : Person(n), roll(r) { cout << "Student ctor\n"; } void show() const { intro(); cout << "Roll: " << roll << '\n'; }
~Student() { cout << "Student dtor\n"; }
};
int main() {
    Student s("Asha", 21);
    s.show();
}
