# Developer Documentation

## 📦 System Architecture

**Component Diagram:**
```mermaid
graph TD
    A[Tkinter Interface] -->|Sends data| B[Prioritization Logic]
    B -->|Stores/Retrieves| C[(SQLite Database)]
    B -->|Displays| A
```

**Main Dependencies:**
- `tkinter` (graphical interface)
- `sqlite3` (database)
- `datetime` (date handling)

## 🧮 Prioritization Algorithm

**Calculation Formula:**
```
priority = (importance × 10) - days_remaining
```

**Variables:**
- `importance`: Scale from 1 to 10 (10 = maximum importance)
- `days_remaining`: Days until deadline

**Practical Example:**
```python
# Input:
importance = 8
deadline = "2024-06-25"  # Today is 2024-06-20
days_remaining = 5

# Calculation:
priority = (8 × 10) - 5 = 75
```

## 🛠️ Environment Setup

**1. Clone repository:**
```bash
git clone https://github.com/your-username/task-manager.git
cd task-manager
```

**2. Create virtual environment:**
```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate
```

**3. Install dependencies:**
```bash
pip install -r requirements.txt
```

## 📂 Project Structure
```
/task-manager
│
├── main.py                 # Main entry point
├── database.py             # Database management
│   ├── create_tables()
│   ├── add_task()
│   └── calculate_priority()
│
├── gui/                    # Graphical interface
│   ├── main_window.py
│   └── components/
│       ├── tasks_table.py
│       └── form.py
│
└── tests/                  # Unit tests
    ├── test_priority.py
    └── test_db.py
```

## 🔄 Data Flow
1. User interacts with Tkinter interface
2. Data is validated and sent to prioritization module
3. System calculates priority and stores in SQLite
4. Interface displays tasks sorted by priority

## 🐛 Bug Reporting
To report issues:
1. Check existing issues
2. Create new issue with:
   - Detailed description
   - Reproduction steps
   - Screenshot (if applicable)
   - Environment (OS, Python version)

## 📝 Code Conventions
- Variable names in English (recommended)
- Google Style docstrings
- 4-space indentation
- Comments in Spanish/English depending on audience

## 📜 License
This project uses [MIT License](LICENSE).