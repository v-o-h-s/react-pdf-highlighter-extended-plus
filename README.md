# react-pdf-highlighter-extended-plus

[![Node.js CI](https://github.com/gyro-mc/react-pdf-highlighter-extended-plus/actions/workflows/node.js.yml/badge.svg)](https://github.com/gyro-mc/react-pdf-highlighter-extended-plus/actions/workflows/node.js.yml)
[![npm version](https://badge.fury.io/js/react-pdf-highlighter-extended-plus.svg)](https://badge.fury.io/js/react-pdf-highlighter-extended-plus)

`react-pdf-highlighter-extended-plus` is a [React](https://reactjs.org/) library for highly customizable PDF annotation on the web. It supports text and rectangular highlights, and leverages [PDF.js](https://github.com/mozilla/pdf.js) as its viewer. Highlight data is viewport-independent, making it easy to store on a server.

This library is a **fork created by [gyro-mc](https://github.com/gyro-mc)** because development on the original [`react-pdf-highlighter`](https://github.com/agentcooper/react-pdf-highlighter) has stopped. It includes modern updates and bug fixes to ensure compatibility and stability.

---

## Key Features

### Original features from react-pdf-highlighter
- Text and area highlights
- Zoom support
- `TextHighlight` and `AreaHighlight` components
- `MonitoredHighlightContainer` for hover tips and comments

### New additions / fixes in react-pdf-highlighter-extended-plus
- React 19 compatible
- PDF.js worker fix for stable rendering
- Page selection support for multi-page annotations
---

## Installation

```bash
npm install react-pdf-highlighter-extended-plus --save
# Requires React >=19
```

For detailed documentation and usage examples, refer to the original library docs: [react-pdf-highlighter-extended](https://github.com/DanielArnould/react-pdf-highlighter-extended)
