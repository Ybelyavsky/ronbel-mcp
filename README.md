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
--data '{"fefco":"0201","length":600,"width":400,"height":400,"type":"t23","color":"bury","print":"print_no","quantity":1000}'
```

Ответ: `price: 88.21` RUB/шт., срок ~15 дней, ссылка на страницу заказа.

## Документация

- [API documentation](api_box.md) / https://app.ronbel.ru/api_box.md
- [Factory website](https://ronbel.ru)

## Контакты / Contacts

zakaz@ronbel.ru, +7 495 278-02-09