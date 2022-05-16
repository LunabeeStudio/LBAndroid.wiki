![](https://img.shields.io/maven-central/v/studio.lunabee.compose/lbcaccessibility?style=for-the-badge)

### Introduction
This is the official documentation of `LbcAccessibility` module. This module provides a set of `Modifier` extensions for accessibility, and some Composable ready to use!

### How to use it

In your Gradle file, add
```
implementation("studio.lunabee.compose:lbcaccessibility:_")
```
Replace `_` by the last version if you are not using [RefreshVersions plugin](https://github.com/jmfayard/refreshVersions).

### AccessibilityDescription

We provide an `AccessibilityDescription` class that wrapped some basics parameters for accessibility:
```kotlin
data class AccessibilityDescription(
    val text: String? = null,
    val contentDescription: String? = null,
    val stateDescription: StateDescription? = null,
    val isHeading: Boolean = false,
)
```

### StateDescription

`StateDescription` is used to describe an element depending on its state (checked/unchecked, on/off...). You can override default behavior with the following object:
```kotlin
data class StateDescription(
    val stateEnabledDescription: String,
    val stateDisabledDescription: String,
)
```

### Modifier extension

Above objects are used with extension method for `Modifier` (see Javadoc for more details):
- `addSemantics`
- `overrideSemantics`
- `addSemanticsToggleable`
- `overrideSemanticsToggleable`

Example of use:
```kotlin
Text(
    text = stringResource(id = "My heading text"),
    modifier = Modifier
        .addSemantics(
            accessibilityDescription = AccessibilityDescription(
                contentDescription = "My custom content description read by Talkback",
                heading = true, // set as heading for quick navigation
            )
         )
)
```

https://user-images.githubusercontent.com/72007948/168591369-d603f2da-95fc-48c5-b582-ce34ae7606a3.mov


### Checkbox

In this first version, we add a simple Checkbox to make it accessible, `AccessibilityCheckBoxRow` (and its stateless version if you need to handle the state on your side). An example of use can be found in `AccessibilityScreen` in the demo app. 

```kotlin
AccessibilityCheckBoxRow(
    initialCheckStateValue = false,
    modifier = Modifier
                .fillMaxWidth()
                .defaultMinSize(minHeight = 48.dp)
                .padding(horizontal = 16.dp, vertical = 8.dp),
    accessibilityDescription = AccessibilityDescription(
                stateDescription = StateDescription(
                    stateEnabledDescription = stringResource(id = R.string.accessibility_screen_custom_content_description_state_enabled),
                    stateDisabledDescription = stringResource(id = R.string.accessibility_screen_custom_content_description_state_disabled),
                )
    )
) {
    Text(
        text = stringResource(id = R.string.accessibility_screen_custom_content_description_checkbox),
        modifier = Modifier
                       .weight(weight = 1f),
   )
}
```

⚠️ According to Google's documentation, you should display this `Checkbox` only if accessibility is enabled. Otherwise, you can directly used a Checkbox with a onCheckedChange callback.

If you don't want to use this `Checkbox`, or make any other Composable toggleable, you can call directly `addSemanticsToggleable` on your `Modifier`. Be aware that your modifier will be applied after `semantics` and `toggleable` functions.

### AccessibilityState
You can use `AccessibilityState` to check if talkback is enabled or not:
```kotlin
@Composable
fun MyComposable() {
	val accessibilityState: AccessibilityState = rememberAccessibilityState()

	if (accessibilityState.isAccessibilityEnabled) {
		// Display a specific Composable
	} else {
		// Normal design.
	}
}
```