# Task-1-py
import os

FILENAME = "tasks.txt"

# Load tasks from file
def load_tasks():
    tasks = []
    if os.path.exists(FILENAME):
        with open(FILENAME, "r") as file:
            for line in file:
                task, status = line.strip().split("|")
                tasks.append({"task": task, "status": status})
    return tasks

# Save tasks to file
def save_tasks(tasks):
    with open(FILENAME, "w") as file:
        for task in tasks:
            file.write(task["task"] + "|" + task["status"] + "\n")

# Display tasks
def view_tasks(tasks):
    if not tasks:
        print("\nNo tasks available.")
        return
    print("\nYour To-Do List:")
    for i, task in enumerate(tasks, 1):
        status = "✔" if task["status"] == "Done" else "✘"
        print(f"{i}. {task['task']} [{status}]")

# Add new task
def add_task(tasks):
    task_name = input("Enter new task: ")
    tasks.append({"task": task_name, "status": "Pending"})
    print("Task added successfully!")

# Update task
def update_task(tasks):
    view_tasks(tasks)
    try:
        task_no = int(input("Enter task number to update: "))
        if 1 <= task_no <= len(tasks):
            new_name = input("Enter updated task: ")
            tasks[task_no - 1]["task"] = new_name
            print("Task updated successfully!")
        else:
            print("Invalid task number!")
    except:
        print("Please enter a valid number.")

# Delete task
def delete_task(tasks):
    view_tasks(tasks)
    try:
        task_no = int(input("Enter task number to delete: "))
        if 1 <= task_no <= len(tasks):
            tasks.pop(task_no - 1)
            print("Task deleted successfully!")
        else:
            print("Invalid task number!")
    except:
        print("Please enter a valid number.")

# Mark task as completed
def mark_completed(tasks):
    view_tasks(tasks)
    try:
        task_no = int(input("Enter task number to mark as completed: "))
        if 1 <= task_no <= len(tasks):
            tasks[task_no - 1]["status"] = "Done"
            print("Task marked as completed!")
        else:
            print("Invalid task number!")
    except:
        print("Please enter a valid number.")

# Main menu
def main():
    tasks = load_tasks()

    while True:
        print("\n===== TO-DO LIST MENU =====")
        print("1. View Tasks")
        print("2. Add Task")
        print("3. Update Task")
        print("4. Delete Task")
        print("5. Mark Task as Completed")
        print("6. Exit")

        choice = input("Enter your choice (1-6): ")

        if choice == "1":
            view_tasks(tasks)
        elif choice == "2":
            add_task(tasks)
        elif choice == "3":
            update_task(tasks)
        elif choice == "4":
            delete_task(tasks)
        elif choice == "5":
            mark_completed(tasks)
        elif choice == "6":
            save_tasks(tasks)
            print("Tasks saved successfully. Goodbye!")
            break
        else:
            print("Invalid choice! Please select 1-6.")