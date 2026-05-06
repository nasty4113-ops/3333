# 3333
random_quote_generator/
│
├── quote_generator.py      # Основной файл программы
├── quotes.json             # Файл для сохранения истории (создаётся автоматически)
├── README.md               # Документация проекта
└── .gitignore              # Git ignore файл

import tkinter as tk
from tkinter import ttk, messagebox, scrolledtext
import random
import json
import os
from datetime import datetime

class RandomQuoteGenerator:
    def __init__(self, root):
        self.root = root
        self.root.title("Random Quote Generator")
        self.root.geometry("700x600")
        self.root.resizable(True, True)
        
        # Предопределённые цитаты
        self.default_quotes = [
            {"text": "Будь изменением, которое ты хочешь видеть в мире.", "author": "Махатма Ганди", "theme": "Мотивация"},
            {"text": "Жизнь — это то, что с тобой происходит, пока ты строишь планы.", "author": "Джон Леннон", "theme": "Жизнь"},
            {"text": "Тот, кто двигает горы, начинает с маленьких камней.", "author": "Конфуций", "theme": "Мотивация"},
            {"text": "В двух словах я могу резюмировать всё, что я узнал о жизни: она продолжается.", "author": "Роберт Фрост", "theme": "Жизнь"},
            {"text": "Не думай о том, что спросила страна, что она может сделать для тебя, а думай о том, что ты можешь сделать для страны.", "author": "Джон Кеннеди", "theme": "Патриотизм"},
            {"text": "Единственный способ сделать отличную работу — любить то, что ты делаешь.", "author": "Стив Джобс", "theme": "Работа"},
            {"text": "Воображение важнее знания.", "author": "Альберт Эйнштейн", "theme": "Творчество"},
            {"text": "Будь смелым и следуй своему сердцу.", "author": "Стив Джобс", "theme": "Мотивация"},
            {"text": "Трудности — это возможности для роста.", "author": "Конфуций", "theme": "Жизнь"},
        ]
        
        # Загрузка истории
        self.history_file = "quotes.json"
        self.history = self.load_history()
        
        # Создание GUI
        self.create_widgets()
        
        # Обновление списка фильтров
        self.update_filter_lists()
        self.update_history_display()
        
        # Центрирование окна
        self.center_window()
    
    def center_window(self):
        """Центрирует окно на экране"""
        self.root.update_idletasks()
        width = self.root.winfo_width()
        height = self.root.winfo_height()
        x = (self.root.winfo_screenwidth() // 2) - (width // 2)
        y = (self.root.winfo_screenheight() // 2) - (height // 2)
        self.root.geometry(f'{width}x{height}+{x}+{y}')
    
    def create_widgets(self):
        """Создаёт все виджеты интерфейса"""
        # Основной фрейм
        main_frame = ttk.Frame(self.root, padding="10")
        main_frame.grid(row=0, column=0, sticky=(tk.W, tk.E, tk.N, tk.S))
        
        # Настройка весов для растягивания
        self.root.columnconfigure(0, weight=1)
        self.root.rowconfigure(0, weight=1)
        main_frame.columnconfigure(1, weight=1)
        main_frame.rowconfigure(3, weight=1)
        
        # Отображение текущей цитаты
        ttk.Label(main_frame, text="Текущая цитата:", font=('Arial', 12, 'bold')).grid(row=0, column=0, columnspan=2, sticky=tk.W, pady=(0, 5))
        
        self.quote_text = scrolledtext.ScrolledText(main_frame, height=5, wrap=tk.WORD, font=('Arial', 10))
        self.quote_text.grid(row=1, column=0, columnspan=2, sticky=(tk.W, tk.E), pady=(0, 10))
        
        # Кнопка генерации
        self.generate_btn = ttk.Button(main_frame, text="🎲 Сгенерировать цитату", command=self.generate_quote)
        self.generate_btn.grid(row=2, column=0, columnspan=2, pady=(0, 15))
        
        # Разделитель
        ttk.Separator(main_frame, orient='horizontal').grid(row=3, column=0, columnspan=2, sticky=(tk.W, tk.E), pady=(0, 10))
        
        # Фильтры
        ttk.Label(main_frame, text="Фильтры:", font=('Arial', 11, 'bold')).grid(row=4, column=0, columnspan=2, sticky=tk.W, pady=(0, 5))
        
        # Фильтр по автору
        ttk.Label(main_frame, text="Автор:").grid(row=5, column=0, sticky=tk.W, padx=(0, 10))
        self.author_filter = ttk.Combobox(main_frame, values=[], state="readonly", width=25)
        self.author_filter.grid(row=5, column=1, sticky=tk.W, pady=(0, 5))
        self.author_filter.bind('<<ComboboxSelected>>', lambda e: self.filter_history())
        
        # Фильтр по теме
        ttk.Label(main_frame, text="Тема:").grid(row=6, column=0, sticky=tk.W, padx=(0, 10))
        self.theme_filter = ttk.Combobox(main_frame, values=[], state="readonly", width=25)
        self.theme_filter.grid(row=6, column=1, sticky=tk.W, pady=(0, 5))
        self.theme_filter.bind('<<ComboboxSelected>>', lambda e: self.filter_history())
        
        # Кнопка сброса фильтров
        self.reset_filter_btn = ttk.Button(main_frame, text="Сбросить фильтры", command=self.reset_filters)
        self.reset_filter_btn.grid(row=7, column=0, columnspan=2, pady=(0, 10))
        
        # Разделитель
        ttk.Separator(main_frame, orient='horizontal').grid(row=8, column=0, columnspan=2, sticky=(tk.W, tk.E), pady=(0, 10))
        
        # История цитат
        ttk.Label(main_frame, text="История цитат:", font=('Arial', 11, 'bold')).grid(row=9, column=0, columnspan=2, sticky=tk.W, pady=(0, 5))
        
        # Фрейм для списка истории с прокруткой
        history_frame = ttk.Frame(main_frame)
        history_frame.grid(row=10, column=0, columnspan=2, sticky=(tk.W, tk.E, tk.N, tk.S), pady=(0, 10))
        history_frame.columnconfigure(0, weight=1)
        history_frame.rowconfigure(0, weight=1)
        
        self.history_listbox = tk.Listbox(history_frame, height=10, font=('Arial', 9))
        scrollbar = ttk.Scrollbar(history_frame, orient="vertical", command=self.history_listbox.yview)
        self.history_listbox.configure(yscrollcommand=scrollbar.set)
        
        self.history_listbox.grid(row=0, column=0, sticky=(tk.W, tk.E, tk.N, tk.S))
        scrollbar.grid(row=0, column=1, sticky=(tk.N, tk.S))
        
        # Добавление новой цитаты
        ttk.Label(main_frame, text="Добавить новую цитату:", font=('Arial', 11, 'bold')).grid(row=11, column=0, columnspan=2, sticky=tk.W, pady=(10, 5))
        
        ttk.Label(main_frame, text="Текст цитаты:").grid(row=12, column=0, sticky=tk.W, padx=(0, 10))
        self.new_quote_text = tk.Text(main_frame, height=3, width=40)
        self.new_quote_text.grid(row=12, column=1, sticky=tk.W, pady=(0, 5))
        
        ttk.Label(main_frame, text="Автор:").grid(row=13, column=0, sticky=tk.W, padx=(0, 10))
        self.new_author = ttk.Entry(main_frame, width=30)
        self.new_author.grid(row=13, column=1, sticky=tk.W, pady=(0, 5))
        
        ttk.Label(main_frame, text="Тема:").grid(row=14, column=0, sticky=tk.W, padx=(0, 10))
        self.new_theme = ttk.Entry(main_frame, width=30)
        self.new_theme.grid(row=14, column=1, sticky=tk.W, pady=(0, 5))
        
        self.add_quote_btn = ttk.Button(main_frame, text="➕ Добавить цитату", command=self.add_quote)
        self.add_quote_btn.grid(row=15, column=0, columnspan=2, pady=(10, 0))
        
        # Статусная строка
        self.status_label = ttk.Label(main_frame, text="Готово", relief=tk.SUNKEN, anchor=tk.W)
        self.status_label.grid(row=16, column=0, columnspan=2, sticky=(tk.W, tk.E), pady=(10, 0))
    
    def update_filter_lists(self):
        """Обновляет списки авторов и тем для фильтрации"""
        authors = sorted(set(quote["author"] for quote in self.history))
        themes = sorted(set(quote["theme"] for quote in self.history))
        
        self.author_filter['values'] = ["Все"] + authors
        self.theme_filter['values'] = ["Все"] + themes
        
        if not self.author_filter.get():
            self.author_filter.set("Все")
        if not self.theme_filter.get():
            self.theme_filter.set("Все")
    
    def generate_quote(self):
        """Генерирует случайную цитату из истории"""
        if not self.history:
            messagebox.showwarning("Нет цитат", "Нет доступных цитат. Пожалуйста, добавьте несколько цитат.")
            return
        
        # Применяем фильтры к выбору цитаты
        filtered_quotes = self.get_filtered_quotes()
        
        if not filtered_quotes:
            messagebox.showwarning("Нет цитат", "Нет цитат, соответствующих выбранным фильтрам.")
            return
        
        quote = random.choice(filtered_quotes)
        self.display_quote(quote)
        self.status_label.config(text=f"Цитата добавлена в историю: {datetime.now().strftime('%H:%M:%S')}")
    
    def get_filtered_quotes(self):
        """Возвращает отфильтрованные цитаты на основе текущих фильтров"""
        filtered = self.history
        
        author = self.author_filter.get()
        if author != "Все":
            filtered = [q for q in filtered if q["author"] == author]
        
        theme = self.theme_filter.get()
        if theme != "Все":
            filtered = [q for q in filtered if q["theme"] == theme]
        
        return filtered
    
    def filter_history(self):
        """Фильтрует отображаемую историю"""
        self.update_history_display()
        self.status_label.config(text=f"Отфильтровано по: автор={self.author_filter.get()}, тема={self.theme_filter.get()}")
    
    def reset_filters(self):
        """Сбрасывает все фильтры"""
        self.author_filter.set("Все")
        self.theme_filter.set("Все")
        self.update_history_display()
        self.status_label.config(text="Фильтры сброшены")
    
    def update_history_display(self):
        """Обновляет отображение списка истории"""
        self.history_listbox.delete(0, tk.END)
        
        filtered_quotes = self.get_filtered_quotes()
        
        if not filtered_quotes:
            self.history_listbox.insert(tk.END, "Нет цитат, соответствующих фильтрам")
            return
        
        for idx, quote in enumerate(filtered_quotes, 1):
            display_text = f"{idx}. \"{quote['text'][:50]}{'...' if len(quote['text']) > 50 else ''}\" — {quote['author']} [{quote['theme']}]"
            self.history_listbox.insert(tk.END, display_text)
    
    def display_quote(self, quote):
        """Отображает цитату в текстовом поле"""
        self.quote_text.delete(1.0, tk.END)
        display = f"\"{quote['text']}\"\n\n— {quote['author']}\nТема: {quote['theme']}"
        self.quote_text.insert(1.0, display)
    
    def add_quote(self):
        """Добавляет новую цитату в историю"""
        text = self.new_quote_text.get(1.0, tk.END).strip()
        author = self.new_author.get().strip()
        theme = self.new_theme.get().strip()
        
        # Проверка на пустые строки
        if not text:
            messagebox.showerror("Ошибка", "Текст цитаты не может быть пустым!")
            return
        
        if not author:
            messagebox.showerror("Ошибка", "Имя автора не может быть пустым!")
            return
        
        if not theme:
            messagebox.showerror("Ошибка", "Тема не может быть пустой!")
            return
        
        new_quote = {
            "text": text,
            "author": author,
            "theme": theme,
            "added_date": datetime.now().isoformat()
        }
        
        self.history.append(new_quote)
        self.save_history()
        self.update_filter_lists()
        self.update_history_display()
        
        # Очистка полей ввода
        self.new_quote_text.delete(1.0, tk.END)
        self.new_author.delete(0, tk.END)
        self.new_theme.delete(0, tk.END)
        
        self.status_label.config(text=f"Цитата добавлена! Всего цитат: {len(self.history)}")
        messagebox.showinfo("Успех", "Цитата успешно добавлена!")
    
    def load_history(self):
        """Загружает историю из JSON файла"""
        if os.path.exists(self.history_file):
            try:
                with open(self.history_file, 'r', encoding='utf-8') as f:
                    loaded_history = json.load(f)
                    # Проверяем, что загруженные данные - список
                    if isinstance(loaded_history, list) and loaded_history:
                        return loaded_history
                    else:
                        return self.default_quotes.copy()
            except (json.JSONDecodeError, IOError):
                return self.default_quotes.copy()
        else:
            return self.default_quotes.copy()
    
    def save_history(self):
        """Сохраняет историю в JSON файл"""
        try:
            with open(self.history_file, 'w', encoding='utf-8') as f:
                json.dump(self.history, f, ensure_ascii=False, indent=2)
        except IOError as e:
            messagebox.showerror("Ошибка", f"Не удалось сохранить историю: {e}")

def main():
    root = tk.Tk()
    app = RandomQuoteGenerator(root)
    root.mainloop()

if __name__ == "__main__":
    main()

    python quote_generator.py

    [
  {
    "text": "Текст цитаты",
    "author": "Автор",
    "theme": "Тема",
    "added_date": "2024-01-15T10:30:00"
  }
]


## Инструкция по настройке Git и публикации:

```bash
# 1. Создайте директорию проекта
mkdir random_quote_generator
cd random_quote_generator

# 2. Инициализируйте Git репозиторий
git init

# 3. Создайте файлы (quote_generator.py, README.md, .gitignore)
# Скопируйте код из соответствующих разделов

# 4. Добавьте файлы в Git
git add .
git commit -m "Initial commit: Random Quote Generator with history and filters"

# 5. Создайте репозиторий на GitHub (через веб-интерфейс)

# 6. Свяжите локальный репозиторий с удалённым
git remote add origin https://github.com/ВАШ_ЛОГИН/random-quote-generator.git

# 7. Отправьте код на GitHub
git branch -M main
git push -u origin main

# 8. Для последующих обновлений
git add .
git commit -m "Описание изменений"
git push
