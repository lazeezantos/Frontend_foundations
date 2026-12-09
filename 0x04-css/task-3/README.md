# 0x04-css - Task 3

## Why is a token named `--color-primary` and not `--blue`?
Semantic naming like `--color-primary` describes the role or purpose of the color rather than its literal hue, allowing the theme to change from blue to another color without breaking the variable's meaning across the codebase.

## Why do you style with classes and not IDs?
Classes are reusable across multiple elements and maintain low CSS specificity, whereas IDs must be unique per page and create overly high specificity that makes styles difficult to override and maintain.

