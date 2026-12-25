# Smart-Shoe-Factory-Order-Management-and-Production-Scheduling-System
Smart Shoe Factory Order Management and Production Scheduling System

A console-based application built in C for SK Shoes Factory to manage incoming customer orders, schedule production stages, undo processed orders, and search/sort order records efficiently using core data structures.

Project Information

• Course Title: Data Structures
• Course Code: CSE 206
• Section: 261_D2
• Student Name: Israt Jahan
• Student ID: 261002145
• Course Teacher: Sagupta Saba Nakshi
• Institution: Green University of Bangladesh (Department of CSE)

Data Structures Used

1. Queue (FIFO): Holds incoming shoe orders so they are processed strictly in the order they arrive (enqueue, dequeue, isEmpty).
2. Stack (LIFO): Stores the history of processed orders so the most recent processed order can be undone (push, pop, isEmpty).
3. Singly Linked List: Models the 5 sequential production stages (Cutting -> Stitching -> Sole Attach -> QC -> Packing).
4. Binary Search Tree (BST): Organizes orders by Order ID for fast O(log n) average-time searching and ascending sorted display via in-order traversal.

Main Features

1. Add New Order: Enqueues a new shoe order into the Queue and indexes it in the Binary Search Tree.
2. Process Next Order: Dequeues the oldest pending order, runs it through all 5 Linked List production stages, and pushes it onto the processed history Stack.
3. Undo Last Processed Order: Pops the most recently processed order from the Stack and moves it back into the Queue.
4. Show Pending Orders in Queue: Displays all orders currently waiting for production.
5. Track Production Stages of an Order: Displays the current status and 5-stage production pipeline for a specific Order ID.
6. Search Order by ID: Quickly finds and displays order details using Binary Search Tree lookup.
7. Display Order IDs in Sorted Order: Lists all orders in ascending Order ID sequence using in-order BST traversal.

Tools & Technologies

• Language: C
• IDE: Code::Blocks
• Compiler: GCC

How to Run

1. Clone this repository or download the .c source file:bash
git clone https://github.com/your-username/smart-shoe-factory-c.git
Use code with caution.
2. Open the project in Code::Blocks (or any C IDE) and click Build & Run, or compile via terminal using GCC:bash
gcc main.c -o shoe_factory
./shoe_factory
Use code with caution.
