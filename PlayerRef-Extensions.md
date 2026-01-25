These methods can be accessed by calling them on any PlayerRef class

## getPlayer()
Get the player from the current player ref

## sendNotification(message: Message)
Send a notification using the NotificationUtil to the current player

## sendNotification(message: String)
Send a notification using the NotificationUtil to the current player

## sendNotification(primaryMessage: Message, secondaryMessage: Message)
Send a notification with a primary and secondary message using the NotificationUtil to the current player

## sendNotification(primaryMessage: String, secondaryMessage: String)
Send a notification with a primary and secondary message using the NotificationUtil to the current player

## sendFormattedMessage(message: String)
Uses the [TextFormat](https://github.com/jacobc16/hytale-wklib/wiki/Text-Formatting) class to send formatted messages

## sendFormattedNotification(message: String)
Uses the [TextFormat](https://github.com/jacobc16/hytale-wklib/wiki/Text-Formatting) class to send formatted notification

## sendFormattedNotification(primaryMessage: String, secondaryMessage: String)
Uses the [TextFormat](https://github.com/jacobc16/hytale-wklib/wiki/Text-Formatting) class to send a notification with a primary and secondary formatted message

## getStats()
Returns the player's stat map for things like health, stamina, mana