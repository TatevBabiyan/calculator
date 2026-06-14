# Neon Calculator

A sleek, neon-themed calculator — built as a native iOS SwiftUI app and mirrored as an interactive web app deployed on GitHub Pages.

## Live Demo

**[https://tatevbabiyan.github.io/calculator](https://tatevbabiyan.github.io/calculator)**

Scan the QR code below to open it instantly on your phone:

![QR Code](docs/qr.png)

---

## Features

- Basic arithmetic: `+` `-` `*` `/`
- Scientific functions: `sin` `cos` `tan` `log` `√` `x²` `xʸ`
- Percentage operator `%`
- Smart parentheses `( )`
- Calculation history with tap-to-reuse
- Neon glow UI with gradient buttons
- Haptic feedback (iOS) / vibration (web, where supported)

## Project Structure

```
calculator/
├── calculator/               # iOS SwiftUI source
│   ├── calculatorApp.swift
│   └── ContentView.swift
├── calculator.xcodeproj/     # Xcode project
├── docs/                     # GitHub Pages web app
│   ├── index.html
│   └── qr.png
└── README.md
```

## Running the iOS App

1. Open `calculator.xcodeproj` in Xcode (requires macOS + Xcode 15+).
2. Select an iOS 17+ simulator or physical device.
3. Press **Run** (⌘R).

## Web App Deployment

The `docs/` folder is served via **GitHub Pages** from the `main` branch.

Any push to `main` that changes `docs/` is automatically reflected at the live URL.

---

*Built with SwiftUI (iOS) and vanilla HTML/CSS/JS (web).*
