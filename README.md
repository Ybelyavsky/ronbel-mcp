# Ronbel Box Calculator — MCP Server

MCP-сервер фабрики гофрокоробок «Ронбел» (Московская область, Россия):
онлайн-расчёт цены и сроков изготовления картонных коробок по каталогу FEFCO.

[MCP server for the Ronbel corrugated box factory (Russia): real-time price
and lead-time quotes for custom cardboard boxes by FEFCO design, dimensions,
cardboard grade, color, print type and quantity.]

## Подключение / Configuration

Без авторизации. Добавьте в конфигурацию клиента:

\`\`\`json
{
  "mcpServers": {
    "ronbel-box-calculator": {
      "url": "https://app.ronbel.ru/mcp"
    }
  }
}
\`\`\`

## Инструменты / Tools

| Инструмент | Описание |
|---|---|
| `calculate-box-price` | Цена и сроки коробки по размерам, FEFCO, марке картона, цвету, печати, тиражу |
| `find-similar-boxes` | Похожие коробки по размерам и конструкции |
| `select-box-for-product` | Подбор коробки под габариты товара |
| `calculate-delivery-cost` | Расчёт стоимости доставки |

## Пример запроса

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

Ответ: 
```
 {
    "errors": false, // ошибка, если есть
    "fefco": "0201", // конструкция по каталогу FEFCO
    "length": 600, // длина мм.
    "width": 400, // ширина мм.
    "height": 400, // высота мм.
    "type": "t23", // марка гофрокартона
    "color": "bury", // цвет гофрокартона
    "print": "print_no", // количество  цветов печати
    "quantity": 1000, // количество коробок
    "units": "mm", // единица измерений
    "supplier": "Фабрика Ронбел https://ronbel.ru", // название производителя
    "address": "г.Люберцы, Новомарусинский проезд д.10", // адрес самовывоза
    "url": "https://app.ronbel.ru/korobka/client/samovyvoz/0201/600/400/400/t23/bury/print_no/options_no/price/1000", // url
    "title": "Гофрокороб, Fefco 0201, 600х400х400 мм., Т-23 B бурый", // название товара
    "image": "https://app.ronbel.ru/img/fefco/0201.gif", // изображение конструкции Fefco
    "visualization": "https://app.ronbel.ru/3d/korobka/0201/600/400/400/bury", // 3D визуализация
    "currency": "RUB", // валюта расчета
    "price": 89.42, // цена товара
    "stampPrice": null, // стоимость штанц-формы, если необходима
    "flexoPlatePrice": null, // стоимость флексоформы, если необходима
    "totalSum": 89420, // сумма заказа = коробки + штамп + флексоформа
    "productionPeriod": 24, // срок производства, календарные дни
    "productionDay": "30 июн 2025", // дата готовности
    "calculation": "Гофрокороб, Fefco 0201, 600х400х400 мм., Т-23 B бурый ± 1 000 шт. = 89,42 ₽/шт. ~ 24 дня" // расчет = название товара + штамп + флексоформа + цена + сроки
}
```

## Документация

- [API documentation](api_box.md) / https://app.ronbel.ru/api_box.md
- [Factory website](https://ronbel.ru)

## Контакты / Contacts

zakaz@ronbel.ru, +7 495 278-02-09