<p align="center"><img src="docs/banner.png" alt="Localizable Converter" width="100%"></p>

# Localizable Converter

macOS utility for iOS developers. It searches the compiled localized strings shipped inside the `Pods` folder of a
project and converts compiled (binary plist) `.strings` files back into readable, editable `.strings` files.

## Features

- **Search**: pick a `Pods` folder, or any folder with compiled `.strings` files, and search every key and value across all languages.
- **Convert**: decode compiled `.strings` files into the standard readable format, ready to diff or edit.
- Native SwiftUI interface.

## Requirements

- macOS 12 Monterey or later
- Xcode 13 or later, Swift 5.5 or later

## Build

```sh
git clone https://github.com/mohamedbnhmida/LocalizableConverterApp.git
cd LocalizableConverterApp
open LocalizableConverter.xcodeproj
```

Build and run the `LocalizableConverter` scheme.

## Usage

1. Choose the `Pods` folder (or another folder with compiled `.strings` files).
2. Type a key or a piece of text in the search field to see matches per language.
3. Use **Convert** to write readable `.strings` files.
