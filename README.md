# daniil-syretskih
import tkinter as tk
from tkinter import ttk, messagebox
import random
import json
import os

class TaskGeneratorApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Random Task Generator")
        self.root.geometry("600x500")

        # Предопределённые задачи с типами
        self.tasks = {
            "учёба": ["Прочитать статью", "Решить 5 задач", "Повторить конспект"],
            "спорт": ["Сделать зарядку", "Пробежать 3 км", "100 приседаний"],
            "работа": ["Проверить почту", "Составить отчёт", "Провести встречу"]
        }
        self.history = []

        self.load_history()
        self.setup_ui()

    def setup_ui(self):
        # Поле для добавления новой задачи
        tk.Label(self.root, text="Новая задача:").pack(pady=5)
        self.task_entry = tk.Entry(self.root, width=50)
        self.task_entry.pack(pady=5)

        # Выбор типа задачи
        tk.Label(self.root, text="Тип задачи:").pack(pady=5)
        self.type_var = tk.StringVar(value="учёба")
        type_combo = ttk.Combobox(self.root, textvariable=self.type_var,
                                   values=list(self.tasks.keys()))
        type_combo.pack(pady=5)

        # Кнопка добавления задачи
        add_btn = tk.Button(self.root, text="Добавить задачу",
                           command=self.add_task)
        add_btn.pack(pady=5)

        # Кнопка генерации случайной задачи
        generate_btn = tk.Button(self.root, text="Сгенерировать задачу",
                               command=self.generate_task)
        generate_btn.pack(pady=10)

        # Фильтрация по типу
        tk.Label(self.root, text="Фильтр по типу:").pack(pady=5)
        self.filter_var = tk.StringVar(value="все")
        filter_combo = ttk.Combobox(self.root, textvariable=self.filter_var,
                             values=["все"] + list(self.tasks.keys()))
        filter_combo.pack(pady=5)
        filter_btn = tk.Button(self.root, text="Применить фильтр",
                           command=self.update_history_display)
        filter_btn.pack(pady=5)

        # Отображение истории
        tk.Label(self.root, text="История задач:").pack(pady=5)
        self.history_listbox = tk.Listbox(self.root, height=12, width=70)
        self.history_listbox.pack(pady=5, padx=10, fill=tk.BOTH, expand=True)

        self.update_history_display()

    def add_task(self):
        task = self.task_entry.get().strip()
        task_type = self.type_var.get()

        if not task:
            messagebox.showerror("Ошибка", "Задача не может быть пустой!")
            return

        if task_type not in self.tasks:
            self.tasks[task_type] = []
        self.tasks[task_type].append(task)
        self.task_entry.delete(0, tk.END)
        messagebox.showinfo("Успех", "Задача добавлена!")

    def generate_task(self):
        all_tasks = []
        for task_list in self.tasks.values():
            all_tasks.extend(task_list)

        if not all_tasks:
            messagebox.showwarning("Предупреждение", "Нет задач для генерации!")
            return

        selected_task = random.choice(all_tasks)
        task_type = [k for k, v in self.tasks.items() if selected_task in v][0]
        self.history.append({"task": selected_task, "type": task_type})
        self.save_history()
        self.update_history_display()
        messagebox.showinfo("Сгенерированная задача", f"Выполните: {selected_task} ({task_type})")

    def update_history_display(self):
        self.history_listbox.delete(0, tk.END)
        filter_type = self.filter_var.get()

        for item in self.history:
            if filter_type == "все" or item["type"] == filter_type:
                self.history_listbox.insert(tk.END, f"{item['task']} ({item['type']})")

    def save_history(self):
        with open('tasks.json', 'w', encoding='utf-8') as f:
            json.dump({
                "tasks": self.tasks,
                "history": self.history
            }, f, ensure_ascii=False, indent=4)

    def load_history(self):
        if os.path.exists('tasks.json'):
            with open('tasks.json', 'r', encoding='utf-8') as f:
                data = json.load(f)
                self.tasks = data.get("tasks", self.tasks)
                self.history = data.get("history", [])

if __name__ == "__main__":
    root = tk.Tk()
    app = TaskGeneratorApp(root)
    root.mainloop()
