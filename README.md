📌 Queue Implementation in C++

This project contains a simple implementation of a linear queue using a static array in C++.
It supports the basic queue operations:

enqueue — insert an element

dequeue — remove an element

front_val — get the front element

isEmpty — check if the queue is empty

isFull — check if the queue is full

✅ Features

Implemented using a fixed-size array (capacity = 100)

Simple and easy-to-understand logic

Proper handling of queue overflow and underflow

Prints elements in correct FIFO order

📂 Code Overview
Structure Definition
struct queue {
    int arr[capacity];
    int front = -1;
    int rear = -1;

    bool isEmpty();
    bool isFull();
    void enqueue(int val);
    void dequeue();
    int front_val();
};

🚀 How It Works
Enqueue Operation

If queue is empty → set front = rear = 0

Otherwise → increment rear and insert the element

Prevents overflow using isFull()

Dequeue Operation

If only one element left → reset queue to empty state

Otherwise → move front forward

Prevents underflow using isEmpty()

Access Front Element

Returns the element at front without removing it

🧪 Example Usage
queue q;
q.enqueue(4);
q.enqueue(45);
q.enqueue(1);
q.enqueue(2);

while (!q.isEmpty()) {
    cout << q.front_val() << endl;
    q.dequeue();
}

Output
4
45
1
2

🔧 Compilation & Running
Compile
g++ main.cpp -o queue

Run
./queue

📘 Notes

This is a linear queue, so dequeued positions are not reused.

For better memory efficiency, you can upgrade to a circular queue version.

Capacity is fixed but can be modified by changing the constant:

const int capacity = 100;


If you want, I can also generate:

✅ A circular queue version
✅ A cleaned-up header (.h) + implementation (.cpp)
✅ A version using OOP classes instead of struct
