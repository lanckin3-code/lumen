<p align="center">
  <img src="./assets/banner.jpg" alt="LUMEN — система дизайн-промтов для ИИ" width="100%" />
</p>

<h1 align="center">LUMEN</h1>

<p align="center">
  Дизайн-промты для ИИ, которые убирают шаблонный вид интерфейсов и дают чистую типографику, выверенные отступы, читаемое стекло и аккуратную физику движения.
</p>

---

## Что делает Lumen

Вместо типовых фиолетовых градиентов, одинаковых карточек, мутного стекла и дёрганых анимаций ИИ собирает собранный, читаемый и быстрый интерфейс.

| Промт | Файл | Результат |
| :--- | :--- | :--- |
| **Lumen** | [`versions/0.8-nova/Lumen.md`](./versions/0.8-nova/Lumen.md) | Крупный универсальный промт: понимание задачи с полуслова, живой 5-слойный Motion без мигания, тёплый Material 3 без лишних рамок, реальное преломляющее стекло и чистые палитры. |

Архивы с промтами — в разделе [Releases](../../releases).

---

## Как использовать

1. Скачайте архив из [Releases](../../releases) или откройте нужный `.md`-файл.
2. Отправьте его ИИ перед постановкой задачи.
3. Дождитесь ответа `|||Принял|||`.
4. Опишите интерфейс, который нужно сделать.

---

## Линейка версий

| Версия | Кодовое имя | Состав |
| :--- | :--- | :--- |
| **0.1** | **Vela** | `Liquidglass.md`, `Motion.md` |
| **0.2** | **Solis** | `Liquidglass.md`, `Motion.md`, `AuroraGradients.md` |
| **0.3** | **Dawn** | `Liquidglass.md`, `Motion.md`, `AuroraGradients.md`, `Material3.md` |
| **0.4** | **Halo** | `Liquidglass.md`, `Motion.md`, `AuroraGradients.md`, `Material3.md` |
| **0.5** | **Glint** | `Lumen.md` (все стили в одном файле) |
| **0.6** | **Lyra** | `Lumen.md` (оптическая линза с преломлением + чистые палитры) |
| **0.8** | **Nova** | `Lumen.md` (крупное обновление: протокол исполнения задачи + фиксы Motion / M3 / Liquid Glass) |

---

## Структура репозитория

```text
lumen/
├── assets/
│   └── banner.jpg
├── versions/
│   ├── 0.1-vela/
│   │   ├── Liquidglass.md
│   │   └── Motion.md
│   ├── 0.2-solis/
│   │   ├── AuroraGradients.md
│   │   ├── Liquidglass.md
│   │   └── Motion.md
│   ├── 0.3-dawn/
│   │   ├── AuroraGradients.md
│   │   ├── Liquidglass.md
│   │   ├── Material3.md
│   │   └── Motion.md
│   ├── 0.4-halo/
│   │   ├── AuroraGradients.md
│   │   ├── Liquidglass.md
│   │   ├── Material3.md
│   │   └── Motion.md
│   ├── 0.5-glint/
│   │   └── Lumen.md
│   ├── 0.6-lyra/
│   │   └── Lumen.md
│   └── 0.8-nova/
│       └── Lumen.md
└── README.md
```
