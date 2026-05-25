# 📝 MiMoDoc

### AI Code Documenter — Powered by Xiaomi MiMo V2.5

Paste any function, class, or module. Get clean JSDoc, docstring, GoDoc, Javadoc, or Rust doc comments — with params, returns, throws, and usage examples.

[![Live Demo](https://img.shields.io/badge/Live-Demo-000?style=for-the-badge&logo=github)](https://gyoomei.github.io/mimodoc/)
[![Try Now](https://img.shields.io/badge/Try-Now-6366f1?style=for-the-badge&logo=googlechrome)](https://gyoomei.github.io/mimodoc/)
[![AI](https://img.shields.io/badge/AI-Xiaomi%20MiMo%20V2.5-f97316?style=for-the-badge)](https://huggingface.co/XiaomiMiMo)
[![Languages](https://img.shields.io/badge/Languages-6-22c55e?style=for-the-badge)](#supported-languages)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## 📖 The Problem

Developers spend 20% of their time writing documentation — and most of it is boilerplate JSDoc/docstring that follows predictable patterns. You know *what* the function does. You just can't be bothered to write `@param {number} price - The base price before discount` for the 500th time.

**MiMoDoc fixes that.** Paste code. MiMo reads the logic, infers types, generates complete documentation blocks with parameters, return types, exceptions, and usage examples — ready to paste.

---

## ✨ How it works

```
You paste:    function calculateDiscount(price, discountPercent, taxRate = 0.1) {
                if (price < 0) throw new Error('Price cannot be negative');
                const discounted = price * (1 - discountPercent / 100);
                return discounted * (1 + taxRate);
              }

MiMo writes:  /**
               * Calculates the final price after discount and tax.
               *
               * @param {number} price - The base price before discount
               * @param {number} discountPercent - Discount percentage (0-100)
               * @param {number} [taxRate=0.1] - Tax rate as decimal
               * @returns {number} Final price after discount and tax
               * @throws {Error} If price is negative
               *
               * @example
               * const total = calculateDiscount(100, 20, 0.1);
               * // Returns: 88
               */
```

**That's the entire UX** — paste, generate, copy, commit.

---

## 🎯 Core Features

| Capability | Detail |
|---|---|
| 🔍 **Auto-Detect Language** | JavaScript, TypeScript, Python, Go, Rust, Java |
| 📝 **6 Output Formats** | JSDoc, Python docstring, GoDoc, Javadoc, Rust doc, Markdown |
| 📋 **Per-Function Docs** | Description, params (name, type, description, default), returns, throws |
| 💡 **Usage Examples** | Realistic code examples generated per function |
| ⚡ **Complexity Notes** | Big-O analysis with explanation |
| 📄 **Batch Mode** | Paste whole file — all functions documented |
| 📋 **Copy Individual** | Copy one doc block or all at once |
| 💬 **Ask MiMo** | Code review, bug finding, test writing, line-by-line explanation |
| 📖 **History** | Save up to 20 documented code snippets |
| 🌗 **Dark/Light Mode** | Developer-focused dark theme with syntax highlighting |
| 🌐 **Bilingual EN/ID** | Full Indonesian + English |
| 📱 **Mobile Responsive** | Works on any screen size |

---

## 🔧 Supported Languages

| Language | Doc Format | Example |
|---|---|---|
| **JavaScript** | JSDoc `/** */` | `@param {number} price` |
| **TypeScript** | JSDoc `/** */` | `@param price - description` |
| **Python** | Docstring `""" """` | `Args: price (int): description` |
| **Go** | GoDoc `//` | `// Function does X` |
| **Rust** | RustDoc `///` | `/// # Arguments` |
| **Java** | Javadoc `/** */` | `@param price description` |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Input: Code snippet + language + output format              │
│                          ↓                                   │
│  Code Parser              →  identify functions/classes      │
│  (client-side heuristics)    count params, lines, structure  │
│                          ↓                                   │
│  MiMo V2.5 (Pollinations.ai) → per-function documentation   │
│                               + types, examples, complexity  │
│                          ↓                                   │
│  Doc Renderer             →  syntax-highlighted doc blocks   │
│  (regex-based)               copy-to-clipboard per block     │
│                          ↓                                   │
│  Chat (Pollinations.ai)   →  code review, bugs, tests        │
│  History (localStorage)   →  save documented snippets        │
└─────────────────────────────────────────────────────────────┘
```

**Zero backend.** Everything runs client-side. No API key. No tracking.

---

## 💡 Architecture Decisions

**Why infer types from code instead of requiring type annotations?**
Most legacy codebases don't have TypeScript or type hints. MiMoDoc reads the logic — `price * (1 - discount)` tells it `price` is a number. This makes it useful for existing codebases, not just greenfield projects.

**Why syntax highlighting for doc blocks?**
Documentation is code. JSDoc tags (`@param`, `@returns`), types, and descriptions have different semantic roles. Highlighting them differently makes the output scannable — you can spot a missing `@throws` at a glance.

**Why per-function copy buttons?**
Batch documentation is useful for overview, but you usually paste docs one function at a time. Individual copy buttons let you document incrementally — paste docs for the function you're currently working on.

---

## 🧪 Try these examples

| Language | Code | What you get |
|---|---|---|
| **JS** | `function debounce(fn, delay)` | JSDoc with @param, @returns, throttle comparison example |
| **Python** | `def merge_sort(arr):` | Docstring with Args, Returns, Time Complexity |
| **Go** | `func ParseJSON(data []byte) (*Config, error)` | GoDoc with parameter descriptions and error cases |
| **Rust** | `fn binary_search<T: Ord>(arr: &[T], target: &T)` | RustDoc with # Arguments, # Returns, # Examples |

---

## 🛠️ Stack

- **Frontend:** Vanilla JavaScript, single HTML file (~32KB)
- **AI:** [Xiaomi MiMo V2.5](https://github.com/XiaomiMiMo) via [Pollinations.ai](https://text.pollinations.ai/) — free, no API key
- **Fonts:** [Sora](https://fonts.google.com/specimen/Sora) + [Nunito](https://fonts.google.com/specimen/Nunito) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono)
- **Storage:** localStorage for history
- **Hosting:** GitHub Pages (zero infra cost)

---

## 🚀 Quick Start

```bash
git clone https://github.com/gyoomei/mimodoc.git
cd mimodoc
python3 -m http.server 8080
# Open http://localhost:8080
```

Or just visit the [live demo](https://gyoomei.github.io/mimodoc/).

---

## 📄 License

MIT — document everything, apologize for nothing.

---

**Built with 🧠 [Xiaomi MiMo V2.5](https://github.com/XiaomiMiMo) · Submitted to the [Xiaomi MiMo 100T program](https://100t.xiaomimimo.com/)**
