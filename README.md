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
| **Liquid Glass** | [`versions/0.3-dawn/Liquidglass.md`](./versions/0.3-dawn/Liquidglass.md) | Выразительные полупрозрачные панели с видимым преломлением, ровным фоном без световых полос и чётким контрастом. |
| **Motion** | [`versions/0.3-dawn/Motion.md`](./versions/0.3-dawn/Motion.md) | Быстрые, сдержанные и плавные переходы без тормозов, скачков макета и лишней анимации. |
| **Aurora Gradients** | [`versions/0.3-dawn/AuroraGradients.md`](./versions/0.3-dawn/AuroraGradients.md) | Мягкие объёмные световые градиенты без полосения, резких стыков между секциями и потери читаемости. |
| **Material 3** | [`versions/0.3-dawn/Material3.md`](./versions/0.3-dawn/Material3.md) | Цельный интерфейс по основам Material Design 3: тональные поверхности, состояния нажатий, шкала скруглений и адаптивная навигация. |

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
| **0.4** | **Halo** | В планах |
| **0.5** | **Glint** | В планах |
| **0.6** | **Lyra** | В планах |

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
│   └── 0.3-dawn/
│       ├── AuroraGradients.md
│       ├── Liquidglass.md
│       ├── Material3.md
│       └── Motion.md
└── README.md
```
