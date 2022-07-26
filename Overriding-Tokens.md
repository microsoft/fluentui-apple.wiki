# Overriding Tokens

This document explains how to override tokens from the Fluent Design System using FluentUI's Theming system.

## Overriding Global Tokens

Global tokens are our most fundamental atoms of design information. Overriding these values will likely have *significant* impact across your app, and is not recommended.

However, there are occasionally scenarios where this will be helpful. To do so, create a unique instance of `GlobalTokens` and provide custom values for any token.

```swift
import FluentUI

let globalTokens = GlobalTokens()

// Any Fluent-defined global tokens can be replaced here.
globalTokens.brandColors[.primary] = DynamicColor(light: ColorValue(0xEFF6FC), 
                                                  dark: ColorValue(0x001526))
globalTokens.spacing[.medium] = 27
```

Next, this custom instance of GlobalTokens can be used to initialize a FluentTheme:

```swift
let fluentTheme = FluentTheme(globalTokens: globalTokens)
```

Finally, this custom theme can be attached to the root view of any hierarchy which you'd like to customize:

```swift
self.view.fluentTheme = fluentTheme
```

## Overriding Alias Tokens

Like global tokens, alias tokens are stored on the FluentTheme object, so overriding them uses the same mechanism as described in [Overriding Global Tokens](#overriding-global-tokens).

In addition to hard-coded values, your custom alias tokens can also reference global tokens:

```swift
import FluentUI

let aliasTokens = AliasTokens()

// Hard-coded values work fine.
aliasTokens.foregroundColors[.neutral2] = DynamicColor(light: ColorValue(0xEFF6FC), 
                                               	       dark: ColorValue(0x001526))

// You can also reference global tokens.
let globalTokens = GlobalTokens()
aliasTokens.strokeColors[.neutral1] = globalTokens.brandColors[.primary]

// Create and set a custom theme with these customized token sets.
let fluentTheme = FluentTheme(globalTokens: globalTokens, aliasTokens: aliasTokens)
self.view.fluentTheme = fluentTheme
```

## Overriding Component Tokens

To customize an individual component, consumers can create a subclass of the component's token class in their own code, overriding properties as needed, and provide an instance of this subclass in the control's `overrideTokens` property.

```swift
import FluentUI

class CustomCardNudgeTokens: CardNudgeTokens {
    override var accentIconSize: CGFloat {
        return 27
    }
}

self.cardNudge.state.overrideTokens = CustomCardNudgeTokens()
```

This same custom token override can be registered to apply to all components of this type theme-wide:

```swift
view.fluentTheme.register(controlType: CardNudge.self, tokens: {
    CustomCardNudgeTokens()
})
```