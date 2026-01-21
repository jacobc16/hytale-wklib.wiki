## Create Config

You can create the config how every you like, here is an example:

```kotlin
class ExampleConfig {
	companion object {
		lateinit var config: Config<ExampleConfig>
	}

	val exampleSetting: String = "defaultValue"
	val integerSetting: Int = 42
	val booleanSetting: Boolean = true
}
```

## Setup Config

Inside a `WKPlugin` you must set your config:

> [!IMPORTANT]  
> You must do this in the init method and not in your setup method

```kotlin
init {
	// This will set the config up with your plugin name (same one used in the logger):
	ExampleConfig.config = withConfig()

	// This will set the config to use the name specified
	ExampleConfig.config = withConfig("MyConfigName") // Ends up being myconfigname.json
}
```

## Loading Config

To load your config you can run the following for each config in plugin setup:

```kotlin
override fun setup() {
	ConfigUtil.loadConfig(this, ExampleConfig.config)

	// Get the config's data
	val config = ExampleConfig.config.get()

	LOGGER.info("Loaded Config - Example Setting: ${config.exampleSetting}, Integer Setting: ${config.integerSetting}, Boolean Setting: ${config.booleanSetting}")
}
```