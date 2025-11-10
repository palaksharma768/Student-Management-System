# Student-Management-System
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class Student {
private:
    int rollNo;
    string name;
    float marks;

public:
    // Constructor
    Student() {
        rollNo = 0;
        name = "";
        marks = 0.0;
    }

    // Function to enter student details
   void input() {
        cout << "\nEnter Roll Number: ";
        cin >> rollNo;
        cin.ignore(); // ignore newline
        cout << "Enter Name: ";
        getline(cin, name);
        cout << "Enter Marks: ";
        cin >> marks;
    }

    // Function to display student details
  void display() const {
        cout << "\nRoll No: " << rollNo;
        cout << "\nName   : " << name;
        cout << "\nMarks  : " << marks << endl;
    }

    // Save student record to file
  void saveToFile() {
        ofstream fout("students.txt", ios::app);
        fout << rollNo << "," << name << "," << marks << endl;
        fout.close();
        cout << "Record saved successfully!\n";
    }

    // Static function to read all student records
  static void showAllRecords() {
        ifstream fin("students.txt");
        if (!fin) {
            cout << "No records found.\n";
            return;
        }
        string line;
        cout << "\n--- Student Records ---\n";
        while (getline(fin, line)) {
            cout << line << endl;
        }
        fin.close();
    }
};

// Main menu
int main() {
    int choice;
    Student s;

  while (true) {
        cout << "\n==== Student Management System ====\n";
        cout << "1. Add New Student\n";
        cout << "2. View All Students\n";
        cout << "3. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;

  switch (choice) {
        case 1:
            s.input();
            s.saveToFile();
            break;
        case 2:
            Student::showAllRecords();
            break;
        case 3:
            cout << "Exiting program. Goodbye!\n";
            return 0;
        default:
            cout << "Invalid choice. Try again.\n";
        }
    }
}
