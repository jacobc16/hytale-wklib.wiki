## Create Component and Events

```kotlin
class SubItem(
	var name: String? = null,
	var value: Int = 0
)

class NestedItem(
	var description: String? = null,
	var subItem: SubItem? = null
)

// Component to hold custom player data
class MyPlayerData(
	var customField: String? = null,
	var item: SubItem? = null,
	var nestedItem: NestedItem? = null,
	var mapInts: Map<String, Int> = hashMapOf(),
	var mapStrings: Map<String, String> = hashMapOf(),
	var mapItems: Map<String, SubItem> = hashMapOf()
) : WKComponent<MyPlayerData>("MyPlayerData") {
	override fun clone(): WKComponent<MyPlayerData> {
		return MyPlayerData(customField, item, nestedItem, mapInts.toMap(), mapStrings.toMap(), mapItems.toMap())
	}

	override fun buildCodec(
		fieldName: String,
		field: BuilderField.FieldBuilder<out Any?, in Any, out BuilderCodec.BuilderBase<out Any?, *>?>
	) {
		when (fieldName) {
			"customField" -> field.addValidator(Validators.nonNull())
		}
	}
}


// Event adding custom data when player is ready
class PlayerEvents {
	companion object {
		fun onPlayerReady(event: WKPlayerReadyEvent) {
			event.world.execute {
				val data = event.ensureAndGetComponent<MyPlayerData>("MyPlayerData")

				if (data.customField == null) {
					data.customField = "RandomNumber-${(1000..9999).random()}"
				}

				LOGGER.info("Player ${event.player.displayName} has customField: ${data.customField}")
			}
		}
	}
}
```

## Register Component and Events

Register the component and event in your main plugin class:

```kotlin
override fun setup() {
	Components.register(MyPlayerData::class.java)
	Events.onPlayerReady.register(PlayerEvents::onPlayerReady)
}
```