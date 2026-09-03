# 🛠️ MCP Server (bionic-tools)

**Статус:** ✅ Работает стабильно  
**Порт:** 8090  
**Путь:** `D:\AI_Servers\Agent\mcp_server.py`

## Доступные инструменты
1. **Файлы:** `write_file`, `append_file`, `read_file`, `create_directory`, `list_directory`, `move_file`, `delete_file`
2. **Выполнение:** `run_python_script`, `install_pip_package`, `create_venv`
3. **Память:** `remember`, `recall`, `load_project_memory`, `list_projects`
4. **Система:** `get_system_metrics`, `reset_chat_context`

## Правила использования (из System Prompt)
- Код всегда разбивается на файлы < 1500 символов.
- Запрещено создание `workspace/workspace/`.
- Все пакеты ставятся только в локальный `.venv` проекта.