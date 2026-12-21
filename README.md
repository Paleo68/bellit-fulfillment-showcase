# Bellit · Telegram order fulfillment

**Role** · Full-Stack E-commerce Developer  
**Stack** · PHP, OpenCart, MySQL, Telegram Bot API, Nova Poshta API  
**Case study** · [Bellit store development and automation](https://paultitov.com/work/bellit/)  
**Technical write-up** · [Telegram order fulfillment for OpenCart](https://paultitov.com/insights/telegram-order-fulfillment-bellit/)

```mermaid
flowchart LR
    A["Paid OpenCart order"] --> B["Telegram message and packing PDF"]
    B -->|"Heart from staff"| C["Assembled"]
    D["Nova Poshta waybill polling"] -->|"Shipped / received"| E["OpenCart status and history"]
    E --> F["Bot applies delivery reaction"]
```

| Signal | Effect |
| --- | --- |
| ❤️ from staff | A paid order advances to Assembled |
| Carrier reports shipment | OpenCart records shipment and the bot applies 🕊 |
| Carrier reports receipt | OpenCart records completion and the bot applies 👍 |

## Code sample · Assembly transition

In this simplified example, the adapter supplies a verified Telegram update. OpenCart resolves the order by chat and message IDs and allows the assembly transition from Paid.

```php
function handleAssemblyReaction(array $reaction, OrderStore $orders): bool
{
    $chatId = (string) ($reaction['chat']['id'] ?? '');
    $messageId = (int) ($reaction['message_id'] ?? 0);

    if ($chatId === '' || $messageId < 1 || !containsHeart($reaction['new_reaction'] ?? [])) {
        return false;
    }

    $orderId = $orders->findByTelegramMessage($chatId, $messageId);

    return $orderId !== null && $orders->markAssembledIfPaid($orderId);
}
```

The delivery job records the Telegram reaction status after the bot update succeeds. A later run can retry failed updates. For installment orders, the fulfillment flow can confirm handover with mono after Nova Poshta reports receipt.

## Upwork portfolio copy

**Title** · Bellit | Telegram & Nova Poshta Order Automation

**Role** · Full-Stack E-commerce Developer

**Description**  
I connected OpenCart, Telegram, and Nova Poshta to streamline order fulfillment for Bellit. A manager can mark a paid order as assembled with a heart reaction in Telegram. A scheduled job checks waybill status, updates the order in OpenCart, and posts shipment or delivery reactions in the chat. The workflow also generates packing PDFs and retries failed Telegram updates.

**Skills** · PHP · OpenCart · MySQL · API Integration · Process Automation
