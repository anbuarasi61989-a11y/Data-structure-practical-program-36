# Queue implementation using list

queue = []

# Enqueue operation
def enqueue():
    element = int(input("Enter element to insert: "))
    queue.append(element)
    print("Queue:", queue)

# Dequeue operation
def dequeue():
    if len(queue) == 0:
        print("Queue is empty")
    else:
        removed = queue.pop(0)
        print("Removed element:", removed)
        print("Queue:", queue)

# Display queue
def display():
    print("Queue elements:", queue)


while True:
    print("\n1.Enqueue  2.Dequeue  3.Display  4.Exit")
    choice = int(input("Enter choice: "))

    if choice == 1:
        enqueue()
    elif choice == 2:
        dequeue()
    elif choice == 3:
        display()
    elif choice == 4:
        break
    else:
        print("Invalid choice")# Data-structure-practical-program-36
