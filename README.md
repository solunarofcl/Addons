# ✨ Solunar Addons

Optional standalone CSS add-ons designed for **[Solunar](https://github.com/solunarofcl/Solunar)** and **[Solunar Themes](https://github.com/solunarofcl/Themes)**.

## Available Addons

### 1. Gradients (`gradients.css`)
Adds smooth customizable gradient accents across selected channels, buttons, and highlights.
```css
@import url("https://cdn.jsdelivr.net/gh/solunarofcl/Addons@refs/heads/v2/gradients.css");

:root {
  --gradient-color1: var(--main-color);
  --gradient-color2: var(--hover-color);
  --gradient-direction: 130deg;
}
```

### 2. Server Size (`serversize.css`)
Customize the Discord server/guild icon and folder sizes.
```css
@import url("https://cdn.jsdelivr.net/gh/solunarofcl/Addons@refs/heads/v2/serversize.css");

:root {
  --server-size: 48px;
}
```

> Place addon `@import` rules **above** your main theme `@import` or in your Custom CSS editor.

## Building Locally

```bash
npm install
npm run build
```

## License & Attribution
Licensed under [MIT](LICENSE). Adapted from ClearVision Addons by Nyx / ClearVision Team under [Apache License 2.0](LICENSE-CLEARVISION) (see [NOTICE](NOTICE)).
