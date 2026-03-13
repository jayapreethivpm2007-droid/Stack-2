 Queue using Python (Enqueue and Dequeue)
# Queue implementation using list

queue = []

# Enqueue elements
queue.append(10)
queue.append(20)
queue.append(30)

print("Queue after enqueue:", queue)

# Dequeue element
item = queue.pop(0)
print("Dequeued item:", item)

print("Queue after dequeue:", queue)
Output Example

Queue after enqueue: [10, 20, 30]
Dequeued item: 10
Queue after dequeue: [20, 30]
