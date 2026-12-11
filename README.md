# ✨ Solunar Addons (`v2`)

Clean-room standalone CSS add-ons built specifically for **[Solunar v2](https://github.com/solunarofcl/Solunar/tree/v2)** and **[Solunar Themes v2](https://github.com/solunarofcl/Themes/tree/v2)**.

> Using legacy Solunar `v1`? See the [`main`](https://github.com/solunarofcl/Addons/tree/main) branch instead.

## Available Addons

### 1. Gradients (`gradients.css`)
Adds customizable gradient accents across selected channel sweeps, vertical section ticks, buttons, sliders, and indicators.
```css
@import url("https://cdn.jsdelivr.net/gh/solunarofcl/Addons@refs/heads/v2/gradients.css");

:root {
  --gradient-color1: var(--main-color);
  --gradient-color2: var(--hover-color);
  --gradient-direction: 130deg;
}
```

### 2. Server Size (`serversize.css`)
Customize Discord guild rail icon and folder dimensions.
```css
@import url("https://cdn.jsdelivr.net/gh/solunarofcl/Addons@refs/heads/v2/serversize.css");

:root {
  --server-size: 48px;
}
```

> Place addon `@import` rules **after** your palette/main theme `@import` or inside your Custom CSS editor.

## Building Locally

```bash
npm install
npm run build
```

## License
Licensed under [MIT](LICENSE).
