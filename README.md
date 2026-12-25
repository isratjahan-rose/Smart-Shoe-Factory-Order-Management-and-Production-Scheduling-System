/*
 * SK Shoes Factory - Order Management and Production Scheduling
 * Course  : CSE 206 (Data Structures), Section 261_D2
 * Student : Israt Jahan (ID: 261002145)
 *
 * Data structures:
 *   Queue       - orders waiting to be processed (array)
 *   Stack       - processed orders, used for undo (array)
 *   Linked List - production stages (Cutting, Stitching, ...)
 *   Tree (BST)  - orders sorted by ID, used for search
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX      100
#define STAGES   5

/* ---------- Linked list: production stages ---------- */
struct Stage {
    char name[20];
    struct Stage *next;
};

/* ---------- Tree: order details ---------- */
struct Order {
    int id;
    char customer[50];
    int quantity;
    int stage;                 /* 0 = not started, 5 = completed */
    struct Order *left;
    struct Order *right;
};

/* ---------- Global data ---------- */
int queue[MAX];                /* holds order IDs */
int front = 0;
int rear = 0;

int stack[MAX];                /* holds order IDs */
int top = -1;

struct Stage *stageHead = NULL;
struct Order *root = NULL;

/* ---------- Build the stage linked list ---------- */
void makeStages(void)
{
    const char *names[STAGES] = {"Cutting", "Stitching", "Sole Attach", "QC", "Packing"};
    struct Stage *last = NULL;
    struct Stage *node;
    int i;

    for (i = 0; i < STAGES; i++) {
        node = malloc(sizeof(struct Stage));
        strcpy(node->name, names[i]);
        node->next = NULL;
        if (last == NULL) {
            stageHead = node;
        } else {
            last->next = node;
        }
        last = node;
    }
}

/* ---------- Queue ---------- */
void enqueue(int id)
{
    queue[rear] = id;
    rear++;
}

int dequeue(void)
{
    int id = queue[front];
    front++;
    return id;
}

/* ---------- Stack ---------- */
void push(int id)
{
    top++;
    stack[top] = id;
}

int pop(void)
{
    int id = stack[top];
    top--;
    return id;
}

/* ---------- Tree ---------- */
struct Order *insert(struct Order *node, struct Order *newOrder)
{
    if (node == NULL) {
        return newOrder;
    }
    if (newOrder->id < node->id) {
        node->left = insert(node->left, newOrder);
    } else {
        node->right = insert(node->right, newOrder);
    }
    return node;
}

struct Order *search(struct Order *node, int id)
{
    while (node != NULL && node->id != id) {
        if (id < node->id) {
            node = node->left;
        } else {
            node = node->right;
        }
    }
    return node;
}

void showSorted(struct Order *node)
{
    if (node == NULL) {
        return;
    }
    showSorted(node->left);
    printf("Order ID: %-6d Customer: %s\n", node->id, node->customer);
    showSorted(node->right);
}

/* ---------- Main features ---------- */
void addOrder(void)
{
    struct Order *o;
    int id;

    printf("Order ID: ");
    scanf("%d", &id);

    if (search(root, id) != NULL) {
        printf("This Order ID already exists.\n");
        return;
    }
    if (rear >= MAX) {
        printf("Queue is full.\n");
        return;
    }

    o = malloc(sizeof(struct Order));
    o->id = id;
    o->stage = 0;
    o->left = NULL;
    o->right = NULL;

    printf("Customer name: ");
    scanf(" %49[^\n]", o->customer);
    printf("Quantity (pairs): ");
    scanf("%d", &o->quantity);

    root = insert(root, o);
    enqueue(id);
    printf("Order %d added to the queue.\n", id);
}

void processNext(void)
{
    struct Order *o;
    struct Stage *s;
    int id;

    if (front == rear) {
        printf("No pending orders.\n");
        return;
    }

    id = dequeue();
    o = search(root, id);

    printf("\nProcessing Order %d (%s)\n", id, o->customer);
    s = stageHead;
    while (s != NULL) {
        printf("  %-12s ... Done\n", s->name);
        s = s->next;
    }
    o->stage = STAGES;
    push(id);
    printf("Order %d completed. Saved in history.\n", id);
}

void undoLast(void)
{
    struct Order *o;
    int id;

    if (top < 0) {
        printf("Nothing to undo.\n");
        return;
    }

    id = pop();
    o = search(root, id);
    o->stage = 0;

    front--;                   /* put the order back at the front */
    queue[front] = id;
    printf("Order %d is back at the front of the queue.\n", id);
}

void showPending(void)
{
    struct Order *o;
    int i;

    if (front == rear) {
        printf("No pending orders.\n");
        return;
    }

    printf("%-5s %-10s %-20s %s\n", "No", "Order ID", "Customer", "Quantity");
    for (i = front; i < rear; i++) {
        o = search(root, queue[i]);
        printf("%-5d %-10d %-20s %d\n", i - front + 1, o->id, o->customer, o->quantity);
    }
}

void trackStages(void)
{
    struct Order *o;
    struct Stage *s;
    int id;
    int num = 0;

    printf("Order ID: ");
    scanf("%d", &id);
    o = search(root, id);
    if (o == NULL) {
        printf("Order not found.\n");
        return;
    }

    printf("\nProduction stages of Order %d:\n", id);
    s = stageHead;
    while (s != NULL) {
        num++;
        printf("  %-12s : %s\n", s->name, (o->stage >= num) ? "Done" : "Pending");
        s = s->next;
    }
}

void searchOrder(void)
{
    struct Order *o;
    int id;

    printf("Order ID: ");
    scanf("%d", &id);
    o = search(root, id);
    if (o == NULL) {
        printf("Order not found.\n");
        return;
    }

    printf("Order ID : %d\n", o->id);
    printf("Customer : %s\n", o->customer);
    printf("Quantity : %d pairs\n", o->quantity);
    if (o->stage == STAGES) {
        printf("Status   : Completed\n");
    } else if (o->stage == 0) {
        printf("Status   : Pending\n");
    } else {
        printf("Status   : In progress\n");
    }
}

/* ---------- Main ---------- */
int main(void)
{
    int choice;

    makeStages();

    do {
        printf("\n===== SK SHOES FACTORY =====\n");
        printf("1. Add New Order\n");
        printf("2. Process Next Order\n");
        printf("3. Undo Last Processed Order\n");
        printf("4. Show Pending Orders\n");
        printf("5. Track Production Stages\n");
        printf("6. Search Order by ID\n");
        printf("7. Show All Orders (Sorted)\n");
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
            case 7:
                if (root == NULL) {
                    printf("No orders yet.\n");
                } else {
                    showSorted(root);
                }
                break;
            case 0: printf("Goodbye!\n"); break;
            default: printf("Invalid choice.\n"); break;
        }
    } while (choice != 0);

    return 0;
}
