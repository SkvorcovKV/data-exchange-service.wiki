## 🏗 Сборка из исходного кода

Для разработки и модификации:

### Клонирование репозитория
```
git clone https://github.com/SkvorcovKV/data-exchange-service.git
cd data-exchange-service
```
### Создание виртуального окружения
```
python -m venv venv
.\venv\Scripts\activate
```

### Установка зависимостей
```
pip install -r requirements.txt
```

### Запуск в режиме разработки
```
python app.py
```
### Сборка исполняемого файла
```
pyinstaller --onefile --version-file=version_info.txt app.py
```

📁 Структура проекта
```
data-exchange-service/
├── app.py                    # Основной сервер (Flask)
├── version_info.txt          # Метаданные версии для exe
├── requirements.txt          # Зависимости Python
├── config.ini.example        # Пример конфигурации
├── .gitignore                # Игнорируемые файлы
├── LICENSE                    # Лицензия Apache 2.0
├── EULA.txt                   # Пользовательское соглашение
├── README.md                  # Документация
├── icon.ico                   # Иконка приложения
├── web/                       # Веб-интерфейс
│   ├── index.html
│   ├── styles.css
│   ├── script.js
│   └── logo.jpg
├── build/                      # Временные файлы сборки (игнорируются)
├── dist/                       # Скомпилированные exe (игнорируются)
├── release/                     # Готовые релизы (игнорируются)
└── venv/                        # Виртуальное окружение (игнорируется)
```