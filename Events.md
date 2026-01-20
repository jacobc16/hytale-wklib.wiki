# Events

> [!NOTE]  
> Events should be static methods.

## Supported Events

### Game Events
| Event Name | Event Data Type | Example |
| --- | --- | --- |
| onShutdown | ShutdownEvent | fun onShutdown(event: ShutdownEvent) {} |
| onTreasureChestOpening | TreasureChestOpeningEvent | fun onTreasureChestOpening(event: TreasureChestOpeningEvent) {} |

### Player Events
| Event Name | Event Data Type | Example |
| --- | --- | --- |
| onPlayerReady | WKPlayerReadyEvent | fun onPlayerReady(event: WKPlayerReadyEvent) {} |
| onPlayerConnect | PlayerConnectEvent | fun onPlayerConnect(event: PlayerConnectEvent) {} |
| onPlayerDisconnect | PlayerDisconnectEvent | fun onPlayerDisconnect(event: PlayerDisconnectEvent) {} |
| onPlayerSetupConnect | PlayerSetupConnectEvent | fun onPlayerSetupConnect(event: PlayerSetupConnectEvent) {} |
| onPlayerSetupDisconnect | PlayerSetupDisconnectEvent | fun onPlayerSetupDisconnect(event: PlayerSetupDisconnectEvent) {} |
| onPlayerAddedToWorld | AddPlayerToWorldEvent | fun onPlayerAddedToWorld(event: AddPlayerToWorldEvent) {} |
| onPlayerDrainFromWorld | DrainPlayerFromWorldEvent | fun onPlayerDrainFromWorld(event: DrainPlayerFromWorldEvent) {} |

## Registering events

You can register events like so:
```kotlin
Events.onPlayerReady.register(ClassName::onPlayerReady)
```