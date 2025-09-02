# BEM (Block, Element, Modifier) Naming Guide

This guide provides a comprehensive overview of the BEM methodology for naming CSS and SASS classes. Following this convention leads to more readable, scalable, and maintainable stylesheets.

# 1. Introduction to BEM

## 1.1. What is BEM?

BEM (Block, Element, Modifier) is a naming convention for CSS classes that helps you create independent, reusable UI components. It provides a clear, strict structure for your CSS, making it easier to understand the relationship between HTML and CSS.

## 1.2. Why use BEM?

*   **Modularity**: BEM helps you create independent components, making it easy to reuse them throughout your project.
*   **Readability**: The class names are descriptive and immediately tell you the purpose of an HTML element.
*   **Scalability**: BEM's structure prevents style conflicts in large projects and makes it easier for teams to collaborate.
*   **Specificity**: BEM keeps CSS specificity low and flat, which helps avoid common CSS problems like style overrides and the `!important` rule.

## 1.3. Core Concepts

BEM is composed of three parts:

*   **Block**: A standalone, reusable component that is meaningful on its own. For example, a `menu`, `card`, or `button`.
*   **Element**: A part of a block that has no standalone meaning and is semantically tied to its block. For example, a `menu__item` or a `card__title`.
*   **Modifier**: A flag on a block or an element that changes its appearance, state, or behavior. For example, a `button--primary` or a `card--large`.

# 2. BEM Naming Convention

The standard naming convention uses the following pattern:

`block-name__element-name--modifier-name`

## 2.1. Block

*   Represents the root of a component.
*   Block names should be descriptive and concise (e.g., `header`, `form`, `search-box`).
*   Words are separated by a single hyphen (`-`).

```css
.card { /* ... */ }
.search-form { /* ... */ }
```

## 2.2. Element

*   A part of a block.
*   The element name is separated from the block name by a double underscore (`__`).
*   Element names are also descriptive and can have words separated by a hyphen.

```css
.card__title { /* ... */ }
.search-form__input { /* ... */ }
```

## 2.3. Modifier

*   Changes the style or state of a block or an element.
*   The modifier name is separated from the block or element name by a double hyphen (`--`).
*   Modifiers can be boolean (e.g., `card--hidden`) or key-value (e.g., `button--size-large`).

```css
/* Block modifier */
.card--dark { /* ... */ }

/* Element modifier */
.card__title--highlighted { /* ... */ }
```

# 3. Practical Examples

## 3.1. Simple Block (Button)

```html
<button class="button">Click me</button>
```

```css
.button { /* ... */ }
```

## 3.2. Block with Modifiers (Button States)

```html
<button class="button button--primary">Primary</button>
<button class="button button--disabled">Disabled</button>
```

```css
.button--primary { /* ... */ }
.button--disabled { /* ... */ }
```

## 3.3. Block with Elements (Card)

```html
<div class="card">
  <img class="card__image" src="..." alt="...">
  <h2 class="card__title">Card Title</h2>
  <p class="card__text">Some text here.</p>
</div>
```

```css
.card { /* ... */ }
.card__image { /* ... */ }
.card__title { /* ... */ }
.card__text { /* ... */ }
```

## 3.4. Complex Example (Navigation Menu)

```html
<nav class="main-nav">
  <a class="main-nav__logo" href="/">Logo</a>
  <ul class="main-nav__list">
    <li class="main-nav__item">
      <a class="main-nav__link main-nav__link--active" href="/about">About</a>
    </li>
    <li class="main-nav__item">
      <a class="main-nav__link" href="/contact">Contact</a>
    </li>
  </ul>
</nav>
```

# 4. BEM in SASS/SCSS

SASS makes writing BEM much easier by using its nesting feature and the `&` parent selector.

## 4.1. Nesting with `&`

You can write your BEM classes in a nested structure that mirrors your HTML.

```scss
.card {
  // Block styles
  display: flex;
  flex-direction: column;

  &__image {
    // Element styles
    width: 100%;
  }

  &__title {
    // Element styles
    font-size: 1.5rem;

    &--highlighted {
      // Element modifier styles
      color: blue;
    }
  }

  &--dark {
    // Block modifier styles
    background-color: #333;
    color: white;
  }
}
```

This SCSS will compile to the following flat CSS:

```css
.card {
  display: flex;
  flex-direction: column;
}

.card__image {
  width: 100%;
}

.card__title {
  font-size: 1.5rem;
}

.card__title--highlighted {
  color: blue;
}

.card--dark {
  background-color: #333;
  color: white;
}
```

# 5. Common Mistakes and Best Practices

## 5.1. Avoid Elements of Elements

An element should always be a direct child of a block. Don't do this:

```css
/* AVOID THIS */
.card__header__title { /* ... */ }
```

Instead, think of the `title` as another element of the `card` block:

```css
/* DO THIS */
.card__title { /* ... */ }
```

## 5.2. Keep Selectors Flat

Avoid nesting selectors in your final CSS. BEM is designed to keep specificity low.

```css
/* AVOID THIS */
.card .card__title { /* ... */ }
```

Each BEM class should be able to stand on its own:

```css
/* DO THIS */
.card__title { /* ... */ }
```

## 5.3. Modifier vs. New Block

If a component has significant structural changes, it might be better to create a new block rather than using a modifier. A modifier should only change the appearance or state of an existing block.
