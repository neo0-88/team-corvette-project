# Команда «Корвет» — Сервис подбора питания

**Бригада №13** · ФГБОУ ВО «РГРТУ имени В.Ф. Уткина», факультет вычислительной техники  
Кафедра вычислительной и прикладной математики · 2026  
**Преподаватель:** Светлана Владимировна Крошилина

## О проекте

Сервис подбирает персональный план питания: учитывает цель (похудение / поддержание / набор), параметры пользователя, аллергены, бюджет и время на готовку. План даёт рецепты с пошаговым приготовлением, список покупок, дневник питания и статистику прогресса.

## Целевая аудитория

- Студенты и молодые люди, следящие за формой (18–30 лет)
- Занятые пользователи, готовые тратить на готовку 15–30 минут
- Люди с пищевыми ограничениями (аллергии, непереносимости)

## Состав команды

| ФИО | Роль |
|---|---|
| Тебякин Егор Витальевич | Лидер команды, руководитель разработки ПО |
| Федотов Даниил Сергеевич | Программист |
| Тернавский Александр Антонович | Архитектор данных |
| Суриков Александр Андреевич | Тестировщик |

## Прототип

**Figma:** https://www.figma.com/proto/ncCsn1mSG4itjlCnFYtV5s/%D0%A1%D0%B5%D1%80%D0%B2%D0%B8%D1%81-%D0%BF%D0%BE-%D0%BF%D0%BE%D0%B4%D0%B1%D0%BE%D1%80%D1%83-%D0%BF%D0%B8%D1%82%D0%B0%D0%BD%D0%B8%D1%8F?node-id=6-2&scaling=scale-down&page-id=0%3A1&starting-point-node-id=6%3A2

## Итоговая презентация

**Gamma:** https://gamma.app/docs/-b9b1w93kzf5289n

**PDF:** [practical-work-08/assets/presentation.pdf](practical-works/practical-work-08/assets/presentation.pdf)

## Ход работ

| Работа | Содержание |
|---|---|
| [СР-1](practical-works/practical-work-01/report.md) | Подготовительный этап: команда, роли, RACI, эссе |
| [СР-2](practical-works/practical-work-02/report.md) | Анализ предметной области |
| [СР-3](practical-works/practical-work-03/report.md) | Целевая аудитория: опрос, 3 сегмента, портреты |
| [СР-4](practical-works/practical-work-04/report.md) | Мозговой штурм и функциональные требования Т1–Т8 |
| [СР-5](practical-works/practical-work-05/report.md) | Разработка интерфейса: 8 экранов, навигация, эскизы |
| [СР-6](practical-works/practical-work-06/report.md) | Разработка прототипа в Figma |
| [СР-7](practical-works/practical-work-07/report.md) | Проверка прототипа и доработка по отзывам |
| [СР-8](practical-works/practical-work-08/report.md) | Итоговая презентация и защита |

## Структура репозитория

```
team-corvette-project/
├── README.md
└── practical-works/
    ├── practical-work-01/
    │   ├── report.md
    │   ├── src/ · assets/
    │   └── ОТЧЁТ1ВВПД.docx
    ├── practical-work-02/
    │   ├── report.md
    │   ├── src/ · assets/
    │   └── описания ролей (.txt): руководитель, архитектор, тестировщик
    ├── practical-work-03/
    │   └── report.md · src/ · assets/
    ├── practical-work-04/
    │   └── report.md · src/ · assets/
    ├── practical-work-05/
    │   └── report.md · src/ · assets/   (8 эскизов)
    ├── practical-work-06/
    │   └── report.md · src/ · assets/   (скрины прототипа)
    ├── practical-work-07/
    │   └── report.md · src/ · assets/   (26 скринов до/после)
    └── practical-work-08/
        └── report.md · src/ · assets/   (презентация, скрин структуры, QR)
```

## Направления развития

Backend и база рецептов, расчёт КБЖУ и авторизация, реальные данные вместо плейсхолдеров, визуальный дизайн.
