## 🛠️ MCP Server (bionic-tools)
**Статус:** ✅ Работает стабильно  
**Порт:** 8090  
**Путь:** `D:\AI_Servers\Agent\mcp_server.py`

### 📦 Доступные инструменты

**Файлы:**  
`write_file`, `append_file`, `read_file`, `create_directory`, `list_directory`, `move_file`, `delete_file`, `move_directory`, `delete_directory`

**Выполнение:**  
`run_python_script`, `install_pip_package`, `create_venv`

**Поиск (context-mode):**  
`search_in_project` — целенаправленный поиск по файлам проекта без загрузки в контекст (экономия до 98% контекстного окна)

**Память:**  
`remember`, `recall`, `load_project_memory`, `list_projects`

**Система:**  
`get_system_metrics`, `reset_chat_context`

**Скриншоты:**  
`capture_screen`, `describe_screenshot`

**База знаний:**  
`fix_error` — добавление решения к существующей ошибке

### 🧠 Автоматическая система самообучения

- **Автоматическое логирование ошибок:** При падении скрипта ошибка записывается в `memory_bad.md` с категорией, датой и контекстом
- **Поиск похожих ошибок:** Перед запуском скрипта агент ищет похожие ошибки в базе знаний
- **Три уровня памяти:**
  - `memory_global.md` — глобальная память (кросс-проектная)
  - `workspace/<проект>/memory.md` — память проекта
  - `memory_bad.md` — база знаний об ошибках

### 📋 Правила использования (из System Prompt)

- Код всегда разбивается на файлы < 1500 символов (используется `append_file` для больших файлов)
- Запрещено создание `workspace/workspace/`
- Все пакеты ставятся только в локальный `.venv` проекта
- При ошибках агент сначала ищет решения в `memory_bad.md`

### 🎯 MCP Prompts (готовые сценарии)

- `prompt_get_metrics` — показать загрузку CPU и RAM
- `prompt_list_projects` — список проектов
- `prompt_load_memory` — загрузить память проекта
- `prompt_reset_context` — сбросить контекст модели
- `prompt_recall_memory` — поиск в памяти

---

**Основные изменения:**
1. ✅ Добавлен `search_in_project` (контекстная оптимизация)
2. ✅ Добавлены скриншоты (`capture_screen`, `describe_screenshot`)
3. ✅ Добавлена автоматическая база ошибок (`memory_bad.md`)
4. ✅ Добавлен `fix_error` для ручного добавления решений
5. ✅ Добавлены MCP Prompts
6. ✅ Переименован `memory.md` → `memory_global.md`
7. ✅ Добавлены `move_directory`, `delete_directory`