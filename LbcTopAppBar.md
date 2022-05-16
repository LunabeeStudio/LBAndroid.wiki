![](https://img.shields.io/maven-central/v/studio.lunabee.compose/lbctopappbar?style=for-the-badge)

### Introduction

This is the official documentation of `LbcTopAppBar` module. This module provides a set of Compose TopAppBar in order to reduce boilerplate code in yours projects.

You will find for different type of TopAppBar in this module:
- `LbcTopAppBar` is a simple `TopAppBar` without navigation and optional menus.
- `LbcNavigationTopAppBar` is a simple `TopAppBar` with navigation action and optional menus.
- `LbcLoadingTopAppBar` is equivalent to `LbcTopAppBar`, with a `LinearProgressIndicator`
- `LbcLoadingNavigationTopAppBar` is equivalent to `LbcNavigationTopAppBar`, with a `LinearProgressIndicator`

For each TopAppBar, you will find common parameters. Each TopAppBar is able to handle status bar padding and elevation if requested. 
See the JavaDoc for more details.

### How to use it

In your Gradle file, add
```
implementation("studio.lunabee.compose:lbctopappbar:_")
```
Replace `_` by the last version if you are not using [RefreshVersions plugin](https://github.com/jmfayard/refreshVersions).

For a simple `TopAppBar`, with no elevation and no extra padding, just use:
```kotlin
LbcTopAppBar(
   title = "TopAppBar",
)
```

You can override extra parameters:
```kotlin
LbcTopAppBar(
    title = "TopAppBar",
    applyStatusBarPadding = true, // will add status bar padding, status bar will take the color of the TopAppBar
    elevation = scrollingElevation, // if your elevation depends on a scrolling state for example
)
````

You can also override title Composable if you need more than a simple text:
```kotlin
LbcTopAppBar(
    elevation = AppBarDefaults.TopAppBarElevation,
    titleComposable = {
        Image(
            painter = painterResource(id = R.drawable.ic_logo),
            contentDescription = "The company's logo",
        )
    }
)
```

This is a similar approach for a `LbcNavigationTopAppBar`, with extra parameters
```kotlin
LbcNavigationTopAppBar(
    navigationIconRes = R.drawable.ic_back,
    onNavigationClicked = { popBack() },
    title = "TopAppBar",
    // [...] others parameters
)
```

If you need to display a loader below the `TopAppBar`, you can use:
```kotlin
LbcLoadingTopAppBar(
    title = "TopAppBar",
    isLoading = true,
    showMenuOnLoading = false,
    loaderIndicatorColor = Color.DarkGray,
)
```

For all type of `TopAppBar`, you can add any menu, already wrapped in a `RowScope`:
```kotlin
LbcTopAppBar(
    title = "TopAppBar",
    rowActionsComposable = {
        // You are here in a RowScope, no need to declare a parent Row again
        IconButton()
        IconButton()
    },
)
```

### Exceptions
All components can throw errors if some parameters are not provide or override. There are four TopAppBar depending on your need, choose it wisely 😄. You can find more details in the JavaDoc.