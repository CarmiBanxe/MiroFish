# CLAUDE.md — MiroFish
**Repo:** CarmiBanxe/MiroFish | **Plane:** AI Prediction Engine | **Updated:** 2026-04-12 (FIX-VERIFY-7)

---

## О проекте

**MiroFish** — движок предсказаний на базе мультиагентных технологий.
Группы AI-агентов с независимыми личностями и долгосрочной памятью
взаимодействуют в цифровой «параллельной вселенной».

**Stack:** Node.js (backend) + React (frontend) + Docker

---

## Технологический стек

```
Backend:   Node.js (backend/)
Frontend:  React (frontend/)
Deploy:    Docker / docker-compose
CI:        docker-image.yml
Локали:    locales/ (EN, ZH)
```

---

## Структура проекта

```
backend/       — Node.js API сервер
frontend/      — React веб-интерфейс
static/        — статические файлы (изображения)
locales/       — переводы (EN/ZH)
Dockerfile     — Docker образ
docker-compose.yml  — local dev + prod deploy
```

---

## Команды

```bash
# Локальный запуск
docker-compose up

# Разработка (без Docker)
cd backend && npm install && npm start
cd frontend && npm install && npm start
```

---

## Правила работы

1. **Локализация:** поддерживай синхронность EN и ZH файлов в locales/
2. **Docker:** изменения Dockerfile → тест через `docker build`
3. **Scenarios:** сценарии предсказаний хранятся в `scenarios/`

---

*Workspace: /home/mmber/MiroFish | Stack: Node.js + React + Docker*
