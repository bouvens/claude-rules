# claude-rules

Общие правила для Claude Code: git, CI, секреты, как агенту делать работу и как отчитываться. Каждое правило появилось из реальной ошибки; почему оно такое — в `RATIONALE.md`.

## Установка: скопируй это своему агенту

```text
Install the shared rules from https://github.com/bouvens/claude-rules:
1. Clone it into ~/.claude/claude-rules (or pull if it is already there).
2. Add the line @~/.claude/claude-rules/CLAUDE.md at the end of my ~/.claude/CLAUDE.md. Create the file if it does not exist. Do not overwrite or reorder anything already in it.
3. Compare the shared rules with my existing ones and show me every conflict or duplicate. Ask me which version to keep; change only my own file.
4. Then run the interview from ~/.claude/claude-rules/INTERVIEW.md.
Talk to me in the language of this message.
```

## Или руками

```bash
git clone https://github.com/bouvens/claude-rules ~/.claude/claude-rules
echo '@~/.claude/claude-rules/CLAUDE.md' >> ~/.claude/CLAUDE.md
```

Свой `~/.claude/CLAUDE.md` остаётся твоим: правила подключаются одной строкой-импортом, ничего не перезаписывается. Обновление — `git -C ~/.claude/claude-rules pull`, конкретная версия — `git -C ~/.claude/claude-rules checkout v1`. Правило, которое не подходит, отменяй у себя ниже импорта.

Импортированный файл грузится в каждую сессию, как и твой. Сколько он занимает — `/context`.

## Личная часть

Окружение и то, как с тобой работать, у каждого своё — в общий файл это не входит. `INTERVIEW.md` — промт, по которому агент задаёт вопросы по одному на твоём языке и дописывает личный раздел в твой `~/.claude/CLAUDE.md`. В установочном промте выше он запускается последним шагом.

## Почему файлы для агента на английском

Всё, что лежит в постоянно загружаемых файлах, отправляется модели с каждым запросом. Один и тот же текст обоснований на русском занял 1 569 токенов, на английском — 1 240: на 21% меньше (замер `claude -p`, Haiku, 30.11.2026). Поэтому `CLAUDE.md`, `RATIONALE.md` и `INTERVIEW.md` — на английском, а агент всё равно отвечает на языке пользователя: это правило внутри файла. README читают люди, в контекст он не попадает — он на русском.

## Заслонка от утечки

Агенты охотно делают утечки: вставляют токен из чата в конфиг, коммитят `.env` вместе со всем остальным, переносят реальное имя хоста в пример или понимают "опубликуй мои правила" как "опубликуй весь конфиг". Секрет, попавший в публичный репозиторий, скомпрометирован даже после удаления. Подробнее — `RATIONALE.md`.

Поэтому перед каждым коммитом — проверка, которой всё равно, кто коммитит:

1. Поставь [gitleaks](https://github.com/gitleaks/gitleaks#installing): `brew install gitleaks`, на Linux — пакет дистрибутива или бинарник с релизов.
2. Включи хук в репозитории и заведи список личных слов — имена, хосты, компания, домашний путь:

```bash
git config core.hooksPath .githooks
printf '%s\n' 'имя-компании' 'мой-хост' '/Users/me' > .private-words
```

`.private-words` не попадает в git. Хук отказывает в коммите, если gitleaks нашёл секрет или в изменениях есть слово из списка. Без gitleaks или без списка хук тоже отказывает — заслонка не открывается молча.

Если ведёшь свою публичную копию правил — держи её отдельно от личного файла и переноси правила руками, через эту проверку. Симлинк личного файла в публичный репозиторий — прямой путь к утечке.
