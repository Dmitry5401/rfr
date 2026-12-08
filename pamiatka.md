# Памятка: локальный стенд и git bundle

Для агента полный контекст проекта — skill `rfr` (`.claude/skills/rfr/SKILL.md`).
Ниже — краткая шпаргалка для человека (Windows, Git Bash).

## Запуск стенда

Требования: JDK 25, Node.js 22+, Docker Desktop (демон запущен).

```bash
docker compose up -d          # MySQL :3306, root/secret; дождись healthy
./gradlew runAll              # auth :9001, api :8081
cd rfr-gql-client && npm ci && npm run dev   # :3001
./gradlew e2e                 # все тесты rfr-e2e
```

## Ошибка: порт 3306 занят (`docker compose up -d`)

Если Docker пишет что-то вроде:

```text
ports are not available: ... bind: Only one usage of each socket address ... 3306
```

на хосте уже слушает локальный MySQL (`mysqld.exe`, часто служба `MySQL80`). Команды ниже — из **Git Bash**.

Git Bash превращает аргумент `/FI` в путь `C:/Program Files/Git/FI`. У флага Windows-программы слэш удваивают: `//FI`. `cmd //c "net stop MySQL80"` из обычного терминала заканчивается так: `Системная ошибка 5. Отказано в доступе.` Остановка идёт через запрос UAC.

```bash
# PID в последней колонке
netstat -ano | grep 3306

# ожидается mysqld.exe, сессия Services
tasklist //FI "PID eq <PID>"

# имя службы. Подписи sc на русском в Git Bash отображаются квадратами,
# латинское имя (SERVICE_NAME) читается: чаще всего MySQL80
cmd //c "sc query state= all" | grep -i mysql

# подтвердите запрос UAC. Имя службы подставьте из вывода выше
powershell.exe -Command "Start-Process net -ArgumentList 'stop','MySQL80' -Verb RunAs -Wait"

# пустой вывод — порт свободен
netstat -ano | grep 3306

docker compose up -d
```

Вернуть локальный MySQL:

```bash
powershell.exe -Command "Start-Process net -ArgumentList 'start','MySQL80' -Verb RunAs -Wait"
```

Если службы нет, а `tasklist` всё ещё показывает `mysqld.exe`, завершите процесс с тем же запросом UAC:

```bash
powershell.exe -Command "Start-Process powershell -ArgumentList '-Command','Stop-Process -Id <PID> -Force' -Verb RunAs -Wait"
```

## Остановка

В терминале, где крутится процесс:

- `./gradlew runAll` → **Ctrl+C** (auth :9001 и api :8081)
- `npm run dev` → **Ctrl+C** (фронт :3001)

Если порты остались заняты (из корня репо):

```bash
bash ports.sh                 # kill процессов на 9001, 8081, 3001
```

MySQL:

```bash
docker compose down           # контейнер rfr-mysql; volume mysql-volume сохраняется
```

## Работа с `.bundle` (материалы занятия)

`.bundle` — это **git-архив ветки**, не проект. В IDEA его не открывают через File → Open: содержимое подтягивают в клон `rfr` командами `git fetch` / `git switch`.

### Куда положить файл

Удобно рядом с клоном, например:

```text
C:\Users\<user>\Projects\qa_guru_2026_advanced\
  rfr\                 ← клон репозитория
  rfr-l03.bundle       ← бандл из материалов (буква l = lesson, не цифра 1)
```

Проверка, что файл на месте (**PowerShell**):

```powershell
cd C:\Users\<user>\Projects\qa_guru_2026_advanced
Get-Item .\rfr-l03.bundle
```

Если `не существует` — бандл в другой папке или ещё не скачан. Поиск:

```powershell
Get-ChildItem -Path C:\Users\<user> -Filter *.bundle -Recurse -ErrorAction SilentlyContinue
```

### Пути: PowerShell vs Git Bash

В **Git Bash** путь `C:\Users\...` ломается (`\` — escape). Используйте:

- PowerShell с обычным Windows-путём, или
- прямые слэши: `"C:/Users/<user>/Projects/qa_guru_2026_advanced/rfr-l03.bundle"`

### Список веток внутри бандла

Из корня клона `rfr`:

```powershell
cd C:\Users\<user>\Projects\qa_guru_2026_advanced\rfr
git bundle list-heads ..\rfr-l03.bundle
```

Пример вывода:

```text
10be86b0efabee3c39b30bbd202af740b50b33c0 refs/heads/v3/l03-junit-live
```

Имя ветки здесь — `v3/l03-junit-live` (без префикса `refs/heads/`).

### Подтянуть ветку и переключиться

```powershell
git fetch ..\rfr-l03.bundle v3/l03-junit-live:v3/l03-junit-live
git switch v3/l03-junit-live
```

Отдельная рабочая ветка от кода занятия:

```powershell
git switch -c hw/03-junit-live v3/l03-junit-live
```

После `switch` IDEA обычно сама показывает новую ветку (VCS → Git → Branches).

### Типичные ошибки

| Симптом | Причина | Что сделать |
|---|---|---|
| `could not open '...bundle'` / `не существует` | Нет файла или неверное имя | Проверить имя (`rfr-l03`, не `rfr-103`) и путь через `Get-Item` |
| `C:UsersuserProjects...` без слэшей | Git Bash съел `\` | PowerShell или путь с `/` |
| `need a repository to verify a bundle` | `git bundle verify` вызван вне клона | Сначала `cd` в `rfr`, затем `git bundle verify ..\rfr-l03.bundle` |
