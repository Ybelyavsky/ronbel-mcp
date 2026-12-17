# API документация — Ронбел, онлайн-расчёт картонных коробок

**«Ронбел» — фабрика коробок.** г. Люберцы, Новомарусинский проезд д.10.
Контакты: zakaz@ronbel.ru, +7 495 278-02-09. Сайт: https://ronbel.ru

Это машиночитаемая (Markdown) версия документации: https://app.ronbel.ru/api_box
API работает в тестовом режиме, возможны ошибки и изменения в структуре.

Расчёт бесплатный. Авторизация, ключи и токены не требуются.

---

## 1. Расчёт цены коробки

**Endpoint:** `POST https://app.ronbel.ru/api/box`
**Заголовок:** `Content-Type: application/json`

### Параметры запроса

| Параметр | Тип | Обязательный | Описание |
|---|---|---|---|
| `fefco` | string | да | Конструкция по каталогу FEFCO. Допустимые значения: `0200, 0201, 0203, 0209, 0215, 0217, 0300, 0301, 0330, 0401, 0409, 0410, 0411, 0421, 0422, 0426, 0427, 0428, 0470, 0471` |
| `length` | int | да | Длина, мм (целое > 0) |
| `width` | int | да | Ширина, мм (целое > 0) |
| `height` | int | да | Высота, мм (целое > 0) |
| `type` | string | да | Марка гофрокартона: `mgk` (микрогофра E, тонкий), `t21`, `t22`, `t23`, `t24` (трёхслойный), `p32` (пятислойный BC, толстый), `c42` (семислойный CCC, сверхпрочный) |
| `color` | string | да | Цвет: `bury` (бурый), `bely` (белый) |
| `print` | string | да | Печать: `print_no` (без печати), `print_1` (1 цвет), `print_2` (2 цвета), `print_3` (3 цвета) |
| `quantity` | int | да | Количество коробок (целое > 0) |

### Подсказки для ИИ-агентов

Если пользователь не уточнил параметры, используйте значения по умолчанию: `fefco=0201`, `color=bury`, `type=t22`, `print=print_no`.
Если пользователь просит печать без указания количества цветов — ставьте `print_1`.

Синонимы конструкций FEFCO:

- `0201` — «обычная коробка», «четырехклапанная», «ящик из картона», «транспортная коробка» (regular slotted container, RSC)
- `0427` — «почтовая коробка», «самосборная коробка», «коробка с ушками», «шкатулка» (mailer box)
- `0426` — «коробка под пиццу» (pizza box)
- `0215` — «дно ласточкин хвост» (snap-lock bottom)
- `0330` — «крышка и дно» (lid and base, telescope box)
- `0203` — «клапана вперехлёст» (overlapping flaps)
- `0200` — «без верхних клапанов» (open-top box)

### Пример запроса (cURL)

```bash
curl --location 'https://app.ronbel.ru/api/box' \
--header 'Content-Type: application/json' \
--data '{
    "fefco": "0201",
    "length": 600,
    "width": 400,
    "height": 400,
    "type": "t23",
    "color": "bury",
    "print": "print_no",
    "quantity": 1000
}'
```

### Пример запроса (JSON)

```json
{
    "fefco": "0201",
    "length": 600,
    "width": 400,
    "height": 400,
    "type": "t23",
    "color": "bury",
    "print": "print_no",
    "quantity": 1000
}
```

### Формат ответа (JSON)

```json
{
    "errors": false,
    "fefco": "0201",
    "length": 600,
    "width": 400,
    "height": 400,
    "type": "t23",
    "color": "bury",
    "print": "print_no",
    "quantity": 1000,
    "units": "mm",
    "supplier": "Фабрика Ронбел https://ronbel.ru",
    "address": "г.Люберцы, Новомарусинский проезд д.10",
    "url": "https://app.ronbel.ru/korobka/client/samovyvoz/0201/600/400/400/t23/bury/print_no/options_no/price/1000",
    "title": "Гофрокороб, Fefco 0201, 600х400х400 мм., Т-23 B бурый",
    "image": "https://app.ronbel.ru/img/fefco/0201.gif",
    "visualization": "https://app.ronbel.ru/3d/korobka/0201/600/400/400/bury",
    "currency": "RUB",
    "price": 89.42,
    "stampPrice": null,
    "flexoPlatePrice": null,
    "totalSum": 89420,
    "productionPeriod": 24,
    "productionDay": "30 июн 2025",
    "calculation": "Гофрокороб, Fefco 0201, 600х400х400 мм., Т-23 B бурый ± 1 000 шт. = 89,42 ₽/шт. ~ 24 дня"
}
```

Поля ответа:

- `errors` — `false` или текст ошибки
- `price` — цена за штуку (RUB)
- `totalSum` — сумма заказа = коробки + штамп + флексоформа
- `stampPrice` — стоимость штампа (если требуется), иначе `null`
- `flexoPlatePrice` — стоимость флексоформы (если требуется), иначе `null`
- `productionPeriod` — срок производства, календарные дни
- `productionDay` — дата готовности
- `url` — ссылка на страницу заказа с этим расчётом
- `title` — полное наименование товара
- `image` — эскиз конструкции FEFCO
- `visualization` — 3D-визуализация коробки
- `calculation` — готовая строка расчёта для вывода пользователю

### Ошибки

Если запрос некорректен или расчёт невозможен:

```json
{
    "errors": "Текст ошибки"
}
```

---

## 2. MCP-сервер

Публичный MCP-сервер (Streamable HTTP) с теми же возможностями:

```json
{
    "mcpServers": {
        "ronbel-box-calculator": {
            "url": "https://app.ronbel.ru/mcp"
        }
    }
}
```

Инструменты сервера:

- `calculate-box-price` — расчёт цены и сроков коробки по параметрам (аналог POST /api/box)
- `find-similar-boxes` — подбор похожих коробок по размерам и FEFCO
- `select-box-for-product` — подбор коробки под габариты товара (не меньше и не сильно больше)
- `calculate-delivery-cost` — расчёт стоимости доставки

---

*Документация актуальна на момент публикации. Онлайн-версия: https://app.ronbel.ru/api_box*
