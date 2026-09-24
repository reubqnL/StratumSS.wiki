Absolutely. Since this is for the GitHub Wiki, I'd make it a **proper developer-facing reference** rather than just copying the comments document. It can explain the philosophy, naming, compiler, static/dynamic utilities, and current architecture while matching your README.

Here is the Markdown ready to paste directly into a Wiki page:

# StratumSS CSS Comments & Conventions

This page documents the conventions, architecture, naming philosophy, and design decisions currently used throughout the StratumSS CSS source.

> **Note:** StratumSS is still in early development. Some conventions and compiler behaviour described here represent the intended architecture and may change as the project develops.

---

# Overview

StratumSS is a utility-first CSS framework designed around **clear, explicit, and understandable class names**.

The framework does not create new CSS functionality. Instead, it provides a structured way of using existing CSS properties through utility classes.

For example:

```css
.flex {
    display: flex;
}
```

Can then be used as:

```html
<div class="flex">
    Content
</div>
```

The underlying CSS remains standard CSS:

```css
display: flex;
```

StratumSS simply provides a framework-level interface for using it.

---

# Core Philosophy

The primary goal of StratumSS is to make utility classes easier to understand without requiring developers to memorise large numbers of arbitrary abbreviations.

The framework aims to provide utilities that are:

* Readable
* Explicit
* Predictable
* Consistent
* Based on standard CSS
* Easy for developers to understand

StratumSS should make CSS easier to use rather than attempt to replace CSS.

Developers should always be able to fall back to normal CSS when a framework utility does not provide what they need.

---

# Core CSS File

During early development, StratumSS may keep many utilities together inside a single CSS file.

For example:

```text
src/
├── css/
│   └── framework.css
```

This makes development and experimentation simpler while the framework is still being designed.

As the framework grows, the CSS can be separated into feature-specific files:

```text
src/
├── css/
│   ├── flexbox.css
│   ├── positioning.css
│   ├── spacing.css
│   ├── sizing.css
│   ├── typography.css
│   └── ...
```

The compiler can eventually combine or process these files when generating the final stylesheet.

The large development CSS file is therefore a convenience during development rather than necessarily representing the final architecture.

---

# Comments

Comments within the StratumSS CSS source are intended for developers working on the framework.

They may explain:

* Why a utility exists
* What a utility represents
* How utilities are grouped
* How the compiler may process a utility
* Whether a value may eventually become a variable
* Whether a utility represents a percentage value
* Planned architectural changes

Comments are not part of the CSS API.

For example:

```css
/* PERCENTAGE */

.top-50-percent {
    top: 50%;
}
```

The comment does not affect how the CSS works.

It exists to help developers understand the organisation and intended behaviour of the source.

---

# CSS Property vs StratumSS Utility

A StratumSS utility does not necessarily need to correspond directly to one CSS property.

For example:

```text
content-horizontal-center
```

describes an intended visual result:

```text
Center the content horizontally.
```

Depending on the layout configuration, that intention may require different CSS properties.

This distinction becomes particularly important when working with Flexbox.

---

# Horizontal and Vertical Alignment

StratumSS aims to allow developers to think about layout in visual terms.

For example:

```text
horizontal = left ↔ right

vertical = top ↕ bottom
```

The developer should ideally not need to think about whether Flexbox considers an axis the "main axis" or "cross axis" simply to center something.

For a row:

```css
flex-direction: row;
```

the axes are:

```text
horizontal → main axis
vertical   → cross axis
```

For a column:

```css
flex-direction: column;
```

the axes become:

```text
vertical   → main axis
horizontal → cross axis
```

This is one of the areas where the StratumSS compiler can eventually provide an abstraction over the underlying CSS implementation.

---

# Compiler-Based Axis Translation

Consider:

```html
<div class="flex fdirection-row content-horizontal-center">
```

The intended meaning is:

```text
Center the content horizontally.
```

With a row direction, horizontal corresponds to the main axis.

The compiler could therefore generate:

```css
justify-content: center;
```

However, if the element instead uses:

```html
<div class="flex fdirection-col content-horizontal-center">
```

horizontal corresponds to the cross axis.

The compiler could therefore generate:

```css
align-items: center;
```

Conceptually:

```text
content-horizontal-center
            │
            ▼
     Determine direction
            │
       ┌────┴────┐
       │         │
      row      column
       │         │
       ▼         ▼
justify-     align-
content      items
```

This allows StratumSS utilities to describe **what the developer wants** rather than requiring the developer to understand every internal detail of Flexbox.

---

# Static Utilities

A static utility is a utility that is explicitly defined within the framework.

For example:

```css
.flex {
    display: flex;
}
```

The compiler does not need to calculate a value.

The relationship is simply:

```text
.flex
  ↓
display: flex;
```

Another example:

```css
.p-rel {
    position: relative;
}
```

Static utilities are particularly useful for common CSS values that are unlikely to require arbitrary values.

---

# Dynamic Utilities

Dynamic utilities are utilities whose values can be determined by the compiler.

For example:

```text
flex-grow-22
```

could be interpreted as:

```css
flex-grow: 22;
```

Instead of manually defining:

```text
flex-grow-0
flex-grow-1
flex-grow-2
flex-grow-3
...
flex-grow-22
...
flex-grow-100
```

the compiler can identify the pattern:

```text
flex-grow-{number}
```

and extract the value.

Conceptually:

```text
flex-grow-22
      │
      ▼
Extract "22"
      │
      ▼
flex-grow: 22;
```

This allows the framework to support values that would be impractical to manually define.

---

# Static and Dynamic Utilities Together

Not every utility needs to be dynamic.

For example:

```text
.flex
```

will always represent:

```css
display: flex;
```

There is no value that needs to be extracted.

However:

```text
width-437px
```

contains a value that could realistically be generated by the compiler.

The framework can therefore contain both:

```text
Static utilities
       +
Dynamic utilities
       =
StratumSS
```

This allows commonly used utilities to remain simple while still supporting arbitrary values where they are useful.

---

# Zero Values

Some utilities currently use zero values.

For example:

```css
.marg-0 {
    margin: 0;
}
```

Zero-value utilities may eventually become part of a central StratumSS variable or token system.

A future value system could potentially contain values such as:

```text
0
1
2
4
8
16
32
...
```

The exact token system has not yet been finalised.

Comments identifying zero-value utilities therefore indicate areas that may change as the framework's variable system develops.

---

# Percentage Values

Some CSS properties can use both normal numeric values and percentage values.

For example:

```css
.top-0 {
    top: 0;
}
```

and:

```css
.top-0-percent {
    top: 0%;
}
```

Percentage utilities may be identified within the source using comments such as:

```css
/* PERCENTAGE */
```

The distinction may become less important once the compiler is capable of generating arbitrary values.

For example, a future compiler could potentially interpret:

```text
top-50%
```

as:

```css
top: 50%;
```

The exact arbitrary-value syntax is still subject to the compiler design.

---

# Naming Philosophy

StratumSS uses names intended to be understandable without requiring developers to memorise an unrelated naming system.

Examples include:

```text
.flex
.fwrap
.fgrow-1
.fdirection-row
.content-horizontal-center
.marg-top-0
.pad-left-0
.p-rel
.trans-none
```

Some utilities are intentionally abbreviated.

For example:

```text
fwrap
```

may represent:

```css
flex-wrap
```

and:

```text
fgrow
```

may represent:

```css
flex-grow
```

The current naming system should remain consistent rather than being changed automatically simply to match the full CSS property name.

---

# Naming Consistency

The goal of the naming system is not necessarily to make every utility identical to its underlying CSS property.

Instead, StratumSS aims for a balance between:

```text
Readability
    +
Reasonable class length
    +
Consistency
```

For example:

```text
fdirection-row
```

communicates the concept of flex direction while remaining shorter than:

```text
flex-direction-row
```

The naming system will continue to evolve as the framework develops.

---

# Utility Abstraction

A StratumSS utility may represent a higher-level concept rather than directly exposing the underlying CSS implementation.

For example:

```text
content-horizontal-center
```

could potentially generate:

```css
justify-content: center;
```

or:

```css
align-items: center;
```

depending on the layout configuration.

This is intentional.

The developer describes the desired layout:

```text
horizontal center
```

while the compiler determines the appropriate CSS implementation.

---

# Compiler Architecture

The long-term compiler architecture is expected to follow a process similar to:

```text
Source HTML / JSX / TSX
        │
        ▼
StratumSS Scanner
        │
        ▼
Find StratumSS classes
        │
        ├── Static class
        │
        └── Dynamic class
                │
                ▼
          Value extraction
                │
                ▼
          CSS generation
                │
                ▼
          Generated CSS
                │
                ▼
              dist/
```

The compiler will eventually be responsible for determining which utilities are actually being used and generating the required CSS.

---

# Project Scanner

The first stage of the compiler is the scanner.

The scanner searches project files for StratumSS class names.

For example:

```html
<div class="flex content-horizontal-center">
    <h1 class="content-vertical-center">Title</h1>
</div>
```

The scanner can extract:

```text
flex
content-horizontal-center
content-vertical-center
```

Duplicate classes can then be removed before the classes are passed to later compiler stages.

Conceptually:

```text
HTML
 │
 ▼
Scanner
 │
 ▼
[
    "flex",
    "content-horizontal-center",
    "content-vertical-center"
]
```

The scanner should eventually be separated from the CSS generation system so that each compiler stage has a clear responsibility.

---

# Current Scanner Implementation

The current scanner uses a regular expression to locate `class` attributes.

For example:

```ts
const classRegex = /\bclass\s*=\s*['"](.*?)['"]/g;
```

The scanner then extracts the contents of each class attribute and splits them into individual class names.

For example:

```html
<div class="flex content-horizontal-center">
```

becomes:

```text
flex
content-horizontal-center
```

The scanner currently exposes this functionality through:

```ts
function scanFile(filePath: string)
```

The function reads a file, scans it for classes, removes duplicates, and returns the resulting class list.

---

# Why the Scanner Exists

The scanner allows the compiler to determine which utilities are actually used by a project.

Instead of generating the entire StratumSS framework CSS, the compiler can eventually generate only the utilities required by the project.

For example, if a project uses:

```html
<div class="flex fwrap">
```

the generated stylesheet could eventually contain only the required rules:

```css
.flex {
    display: flex;
}

.fwrap {
    flex-wrap: wrap;
}
```

Unused utilities would not need to be included.

This is one of the main reasons the compiler exists.

---

# Generated CSS

The eventual goal is for the compiler to transform detected StratumSS classes into CSS.

Conceptually:

```text
HTML
 │
 │ class="flex fwrap"
 ▼
Scanner
 │
 ▼
flex
fwrap
 │
 ▼
CSS Generator
 │
 ▼
.flex {
    display: flex;
}

.fwrap {
    flex-wrap: wrap;
}
```

The generated CSS can then be written to the project's distribution directory.

---

# Development vs Production

The CSS currently used during development is not necessarily representative of the final generated stylesheet.

During development, having a large collection of utilities available makes it easier to experiment with the framework.

In production, the compiler can eventually generate only the utilities required by the project.

This provides a path towards a smaller generated stylesheet without requiring developers to manually select every utility.

---

# Comments Are Not the Public API

Comments such as:

```css
/* PERCENTAGE */
```

or:

```css
/* TODO: convert to variables */
```

are implementation documentation.

They should not be treated as StratumSS utilities.

The public API is the actual class naming and compiler behaviour.

For example:

```text
.flex
```

is part of the framework API.

A comment describing `.flex` is not.

---

# Future Architecture

The intended architecture is expected to become more modular as StratumSS develops.

A possible structure is:

```text
StratumSS/
├── src/
│   ├── css/
│   │   ├── flexbox.css
│   │   ├── positioning.css
│   │   ├── spacing.css
│   │   ├── sizing.css
│   │   └── typography.css
│   │
│   ├── compiler/
│   │   ├── scanner.ts
│   │   ├── parser.ts
│   │   ├── generator.ts
│   │   └── ...
│   │
│   └── ...
│
├── examples/
├── images/
├── dist/
├── README.md
├── LICENSE
└── package.json
```

This structure is not final and will evolve as the compiler is developed.

---

# Compiler Responsibilities

The compiler will eventually be responsible for several separate tasks.

## Scanner

Find StratumSS classes within source files.

```text
Source files
     ↓
Scanner
     ↓
Class names
```

## Parser

Determine what each class represents.

```text
flex-grow-22
      ↓
property = flex-grow
value = 22
```

## Generator

Convert the parsed information into CSS.

```text
property = flex-grow
value = 22
      ↓
.flex-grow-22 {
    flex-grow: 22;
}
```

Keeping these responsibilities separate should make the compiler easier to maintain as it becomes more complex.

---

# Important Principles

StratumSS should follow these principles as the project develops:

1. Use standard CSS properties.
2. Make utilities readable and predictable.
3. Keep naming consistent.
4. Support dynamic values through the compiler.
5. Avoid unnecessary duplicate utilities.
6. Generate only the CSS that is required where practical.
7. Keep the compiler modular.
8. Keep the source architecture maintainable.
9. Allow normal CSS to be used when necessary.
10. Prefer clear behaviour over unnecessary abstraction.

---

# Current Status

StratumSS is currently in early development.

The project currently includes:

* Initial project structure
* Flexbox utilities
* Alignment utilities
* Justification utilities
* CSS utility experimentation
* Initial compiler development
* HTML class scanning

The compiler is currently being developed incrementally, beginning with file scanning and class extraction.

Future compiler work will include parsing utilities, handling dynamic values, generating CSS, scanning projects, and eventually providing a command-line interface.

---

# Related Documentation

For the general project overview, installation instructions, roadmap, and contribution information, see the main repository README.

The Wiki is intended to document the **internal concepts and development conventions** of StratumSS, while the README provides the primary introduction to users of the framework.

---

# Important Principle

> **StratumSS should not replace CSS. It should make CSS easier to use.**

The framework provides a layer of readable utilities over standard CSS while the compiler provides the ability to process those utilities automatically.

The long-term goal is to combine:

```text
Readable utilities
        +
Standard CSS
        +
Dynamic values
        +
Automatic generation
        +
Project scanning
        =
StratumSS
```
