# FlexLang Wiki

**Welcome to the official FlexLang Wiki!**

FlexLang is a Python-powered, plugin-based programming language designed to make scripting readable, flexible, and extensible.

With FlexLang, you can create variables, perform calculations, display text, work with lists, import other files, and extend the language using Python plugins.

---

## 📚 Wiki Navigation

* **Home** — Introduction to FlexLang
* Getting Started — Install and run FlexLang
* Syntax Guide — Learn FlexLang syntax
* Variables — Store and use data
* Math — Perform calculations
* Lists — Manage collections of values
* Conditions — Make decisions in your programs
* Error Handling — Handle errors with `try` and `catch`
* Imports — Reuse code from other `.flx` files
* Plugin Development — Create custom language features
* Examples — Explore sample programs
* Troubleshooting — Fix common problems

*Additional pages can be created as these guides are completed.*

---

## 🚀 Your First FlexLang Program

Create a file named `hello.flx`:

```flexlang
create player set "FlexLang"
say "Hello, {player}!"
```

Run it from your terminal:

```powershell
flxrun hello.flx
```

Or, if you have not configured the `flxrun` launcher:

```powershell
py engine.py hello.flx
```

Expected output:

```text
Hello, FlexLang!
```

---

## ✨ What Makes FlexLang Different?

### 🧩 Plugin-powered

FlexLang loads features from its `features/` directory. Developers can add capabilities by writing Python plugins rather than putting every feature into the core engine.

### 📖 Readable syntax

FlexLang aims to make scripts understandable at a glance.

```flexlang
create score set 10
score = score + 5
say "Score: {score}"
```

### 📦 Reusable code

Import other FlexLang files to reuse functionality across projects.

```flexlang
import "helper.flx"
```

### 🛠️ Extensible

Create your own plugins to introduce custom syntax and new capabilities.

---

## 📁 Project Structure

A typical FlexLang project may contain:

```text
FlexLang/
├── engine.py
├── studio.py
├── selftest.py
├── FLEXLANG_GUIDE.txt
├── features/
│   ├── create.py
│   ├── math.py
│   ├── say.py
│   └── ...
├── examples/
├── README.md
├── LICENSE
└── .gitignore
```

The exact files depend on your current version.

---

## 🧪 What Can You Build?

FlexLang can be used for experiments and projects such as:

* Text-based games
* Calculators
* Small automation scripts
* Custom scripting systems
* Reusable code libraries
* Game-development experiments

Your projects are limited by the features and plugins available in your installation.

---

## 📌 Important Links

* **GitHub Repository:** https://github.com/Fr066yguy/Flexlang
* **Installation Guide:** See the repository README
* **License:** Read the `LICENSE` file before using or modifying the source code

---

## 🗺️ About This Wiki

This wiki documents FlexLang's syntax, features, development tools, and plugin system.

As FlexLang grows, this wiki will expand with more tutorials, examples, and technical documentation.

**FlexLang — Built with Python. Extended with plugins. Made to evolve.**
