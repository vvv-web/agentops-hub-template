# agentops-hub — шаблон AgentOps (Markdown)

Небольшой **переиспользуемый скелет** «ops-hub»: рабочая память для эксплуатации **с ИИ-агентами** поверх IaC/CI. Идея близка к [AgentOps: следующий слой после Infrastructure as Code](https://habr.com/ru/articles/1030442/) (контекст, память, цикл обновления карты).

**Здесь нет кода** — только структура файлов и соглашения. Секреты в репозиторий не кладутся.

---

## Как получить шаблон в свой проект

### Вариант 1: клонировать и скопировать каталог

```bash
git clone https://github.com/vvv-web/agentops-hub-template.git
cp -a agentops-hub-template/ /path/to/your-project/ops-hub
# или только нужные файлы; затем удалите клон:
rm -rf agentops-hub-template
```

### Вариант 2: sparse-checkout (без полного клона истории)

```bash
git clone --filter=blob:none --sparse https://github.com/vvv-web/agentops-hub-template.git _tpl
cd _tpl && git sparse-checkout set --cone . && cd ..
cp -a _tpl/ /path/to/your-project/ops-hub && rm -rf _tpl
```

### Вариант 3: архив с GitHub

На странице репозитория: **Code → Download ZIP**, распаковать и скопировать содержимое в свой репозиторий (например в `ops-hub/`).

После копирования открой **`COPY_TO_NEW_PROJECT.md`** и замени плейсхолдер **`PROJECT_NAME`**.

---

## Структура (после копирования в продукт)

| Путь | Назначение |
|------|------------|
| `AGENTS.md` | Правила для агента в рамках этого ops-hub. |
| `decisions.md` | Решения (ADR-лайт). |
| `OPERATIONAL_CYCLE.md` | Цикл: контекст → реальность → дельта → проверка → память. |
| `contours/<имя>/` | Контур: среда, хост или VPS. |
| `contours/<имя>/current.md` | Что за контур сейчас (роль, адреса, подтверждено / предположение). |
| `contours/<имя>/services.md` | Службы, порты, контейнеры, пути, домены, systemd. |
| `contours/<имя>/log.md` | Короткая история действий. |
| `contours/<имя>/runbook.md` | Вход, проверки, восстановление; где не хранить секреты. |
| `contours/_retired/` | Выведенные из эксплуатации записи. |

**Skills** дают *как* сделать процедуру; **ops-hub** задаёт *где* и в каком контуре.

---

## Лицензия

MIT — см. `LICENSE`.
