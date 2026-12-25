#include <stdio.h>
#include <stdlib.h>

// Order structure
struct Order {
    int id;
    char customer[50];
    int quantity;
    int stage;
    struct Order *left, *right;
};

// Linked List for production stages
struct Stage {
    char name[30];
    struct Stage *next;
};

// Queue and Stack
int queue[100], stack[100];
int front = 0, count = 0, top = -1;

struct Order *root = NULL;
struct Stage *head = NULL;

// Create production stages
void createStages() {
    char names[5][30] = {
        "Cutting", "Stitching",
        "Sole Attach", "QC", "Packing"
    };

    struct Stage *last = NULL;

    for (int i = 0; i < 5; i++) {
        struct Stage *newNode =
            malloc(sizeof(struct Stage));

        sprintf(newNode->name, "%s", names[i]);
        newNode->next = NULL;

        if (head == NULL)
            head = newNode;
        else
            last->next = newNode;

        last = newNode;
    }
}

// Search order in BST
struct Order *search(struct Order *node, int id) {
    if (node == NULL || node->id == id)
        return node;

    if (id < node->id)
        return search(node->left, id);

    return search(node->right, id);
}

// Insert order in BST
struct Order *insert(struct Order *node,
                     struct Order *newOrder) {
    if (node == NULL)
        return newOrder;

    if (newOrder->id < node->id)
        node->left = insert(node->left, newOrder);
    else
        node->right = insert(node->right, newOrder);

    return node;
}

// Add new order
void addOrder() {
    if (count == 100) {
        printf("Queue is full.\n");
        return;
    }

    int id;
    printf("Enter Order ID: ");
    scanf("%d", &id);

    if (search(root, id) != NULL) {
        printf("Duplicate ID!\n");
        return;
    }

    struct Order *newOrder =
        malloc(sizeof(struct Order));

    newOrder->id = id;

    printf("Enter Customer Name: ");
    scanf(" %49[^\n]", newOrder->customer);

    printf("Enter Quantity: ");
    scanf("%d", &newOrder->quantity);

    newOrder->stage = 0;
    newOrder->left = NULL;
    newOrder->right = NULL;

    root = insert(root, newOrder);

    queue[(front + count) % 100] = id;
    count++;

    printf("Order added successfully.\n");
}

// Process next order
void processNext() {
    if (count == 0) {
        printf("Queue is empty.\n");
        return;
    }

    int id = queue[front];
    front = (front + 1) % 100;
    count--;

    struct Order *order = search(root, id);
    struct Stage *temp = head;

    printf("Processing Order %d\n", id);

    while (temp != NULL) {
        printf("%s ... Done\n", temp->name);
        order->stage++;
        temp = temp->next;
    }

    stack[++top] = id;

    printf("Order completed.\n");
}

// Undo last processed order
void undoLast() {
    if (top == -1) {
        printf("Stack is empty.\n");
        return;
    }

    int id = stack[top--];

    struct Order *order = search(root, id);
    order->stage = 0;

    front = (front + 99) % 100;
    queue[front] = id;
    count++;

    printf("Order %d returned to queue.\n", id);
}

// Show pending orders
void showPending() {
    if (count == 0) {
        printf("No pending orders.\n");
        return;
    }

    printf("Pending Orders: ");

    for (int i = 0; i < count; i++) {
        printf("%d ", queue[(front + i) % 100]);
    }

    printf("\n");
}

// Track production stages
void trackStages() {
    int id;
    printf("Enter Order ID: ");
    scanf("%d", &id);

    struct Order *order = search(root, id);

    if (order == NULL) {
        printf("Order not found.\n");
        return;
    }

    struct Stage *temp = head;
    int i = 0;

    while (temp != NULL) {
        printf("%s : ", temp->name);

        if (i < order->stage)
            printf("Done\n");
        else
            printf("Pending\n");

        i++;
        temp = temp->next;
    }
}

// Search and display order
void searchOrder() {
    int id;
    printf("Enter Order ID: ");
    scanf("%d", &id);

    struct Order *order = search(root, id);

    if (order == NULL) {
        printf("Order not found.\n");
        return;
    }

    printf("ID: %d\n", order->id);
    printf("Customer: %s\n", order->customer);
    printf("Quantity: %d\n", order->quantity);

    if (order->stage == 5)
        printf("Status: Completed\n");
    else
        printf("Status: Pending\n");
}

// Display all orders in sorted order
void showSorted(struct Order *node) {
    if (node == NULL)
        return;

    showSorted(node->left);

    printf("ID: %d, Customer: %s, Quantity: %d\n",
           node->id, node->customer, node->quantity);

    showSorted(node->right);
}

// Main function
int main() {
    int choice;

    createStages();

    do {
        printf("\n--- Smart Shoe Factory ---\n");
        printf("1. Add New Order\n");
        printf("2. Process Next Order\n");
        printf("3. Undo Last Order\n");
        printf("4. Show Pending Orders\n");
        printf("5. Track Production Stages\n");
        printf("6. Search Order\n");
        printf("7. Show All Orders Sorted\n");
        printf("0. Exit\n");

        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: addOrder(); break;
            case 2: processNext(); break;
            case 3: undoLast(); break;
            case 4: showPending(); break;
            case 5: trackStages(); break;
            case 6: searchOrder(); break;
            case 7: showSorted(root); break;
            case 0: printf("Program ended.\n"); break;
            default: printf("Invalid choice.\n");
        }

    } while (choice != 0);

    return 0;
}
