# Overriding Tokens

This document explains how to override tokens from the Fluent Design System using FluentUI's Theming system.

## Overriding Global Tokens

Global tokens are our most fundamental atoms of design information - as such, overriding these values is not supported.

## Overriding Alias Tokens

Alias tokens are stored on the `FluentTheme` object, and as such can be customized when creating a new instance of `FluentTheme`.

In addition to hard-coded values, your custom alias tokens can also reference global tokens:

```swift
import FluentUI

var colorOverrides = [FluentTheme.ColorToken: UIColor]()

// Hard-coded values work fine.
colorOverrides[.background1] = UIColor(light: UIColor(hexValue: 0xEFF6FC), 
                                       dark: UIColor(hexValue: 0x001526))

// You can also reference global tokens.
colorOverrides[.stencil1] = GlobalTokens.brandColor(.comm80)

// Create and set a custom theme with these customized token sets.
let fluentTheme = FluentTheme(colorOverrides: colorOverrides)
self.view.fluentTheme = fluentTheme
```

## Overriding Component Tokens

To customize an individual component, consumers can directly modify values in the control's `tokenSet` property.

```swift
import FluentUI

self.cardNudge.tokenSet[.cornerRadius] = 8.0
self.cardNudge.tokenSet[.outlineColor] = GlobalTokens.neutralColor(.grey12)
```

This same custom token override can be registered to apply to all components of this type theme-wide:

```swift
view.fluentTheme.register(tokenSetType: CardNudgeTokenSet.self, tokenSet: [
    .cornerRadius: 8.0,
    .outlineColor: GlobalTokens.neutralColor(.grey12)
])
```