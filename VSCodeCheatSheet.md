Here is a targeted cheat sheet for [VS Code](https://code.visualstudio.com/), optimized specifically for Front-End Development (HTML, CSS, JavaScript, and TypeScript).

## 🎨 Front-End Power Shortcuts
These shortcuts speed up the specific workflows of building UI and styling elements.

| Action | Windows / Linux | macOS |
|---|---|---|
| Trigger Emmet Expansion (e.g., type div.card>ul>li*3 + key) | Tab (or Ctrl + E) | Tab (or ⌃ + E) |
| Toggle Word Wrap (Crucial for long HTML/SVG lines) | Alt + Z | ⌥ + Z |
| Open Live Server Preview (Requires Live Server extension) | Alt + L then Alt + O | ⌘ + L then ⌘ + O |
| Format Document (Prettier / CSS / HTML alignment) | Shift + Alt + F | ⇧ + ⌥ + F |
| Show CSS/JS Suggestions / Auto-complete | Ctrl + Space | ⌃ + Space |
| Show Hover Definition (See CSS specs or JS types) | Ctrl + K then Ctrl + I | ⌘ + K then ⌘ + I |


## 🔍 Search & UI Navigation
Quickly jump between your components, stylesheets, and assets.

| Action | Windows / Linux | macOS |
|---|---|---|
| Command Palette (Run any command/extension action) | Ctrl + Shift + P | ⌘ + ⇧ + P |
| Quick Open (Search and open components/files by name) | Ctrl + P | ⌘ + P |
| Go to Symbol (Jump directly to a CSS class or JS function) | Ctrl + Shift + O | ⌘ + ⇧ + O |
| Find in Files (Search text across the whole project) | Ctrl + Shift + F | ⌘ + ⇧ + F |
| Toggle Integrated Terminal (For npm, Vite, or Next.js) | `Ctrl + `` | `⌃ + `` |
| Toggle Sidebar (Hide/Show Explorer panel) | Ctrl + B | ⌘ + B |


## ✍️ Multi-Cursor & Code Editing
Write layout variations or rename multiple classes simultaneously.

| Action | Windows / Linux | macOS |
|---|---|---|
| Insert Multi-Cursor (Click anywhere to type in multiple places) | Alt + Click | ⌥ + Click |
| Add Cursor Above / Below (Great for lists or CSS rules) | Ctrl + Alt + Up / Down | ⌥ + ⌘ + Up / Down |
| Select Next Match (Highlight and edit identical class names) | Ctrl + D | ⌘ + D |
| Move Line Up / Down (Reorder HTML tags or CSS properties) | Alt + Up / Down | ⌥ + Up / Down |
| Duplicate Line Up / Down | Shift + Alt + Up / Down | ⇧ + ⌥ + Up / Down |
| Toggle Line Comment (<!-- --> or /* */ or //) | Ctrl + / | ⌘ + / |


## ⚡ Recommended Extensions for Front-End
If you want to turn VS Code into the ultimate front-end environment, install these from the Extensions tab (Ctrl+Shift+X / ⌘+⇧+X):

* Prettier - Code formatter: Automatically fixes alignment, quotes, and semi-colons on save.
* Live Server: Spawns a local development server with live reload for static HTML/CSS/JS.
* Tailwind CSS IntelliSense: Adds autocomplete, linting, and hover previews for Tailwind utility classes.
* Auto Rename Tag: Automatically renames paired HTML/XML tags when you change the opening or closing one.

Would you like me to generate a configuration file (settings.json) to automatically format your code on save, or do you want a printable Markdown file of these shortcuts?

---

# How to Install Visual Studio Code (VS Code) on Ubuntu

**Visual Studio Code (VS Code)** is a free, lightweight code editor developed by [Microsoft](https://www.microsoft.com?utm_source=chatgpt.com).

It supports Java, Python, JavaScript, TypeScript, C/C++, HTML, CSS, and many other programming languages.

Since you are setting up Ubuntu for Java, Python, Node.js, Git, and Maven development, VS Code is an excellent addition to your development environment.

I recommend installing VS Code using the **official Microsoft APT repository**. This method provides automatic updates through Ubuntu's package manager.

## 1. Check whether VS Code is already installed

Open a terminal (`Ctrl + Alt + T`) and execute:

```bash
code --version
```

If VS Code is installed, you will see its version number.

Otherwise, Ubuntu may display:

```text
Command 'code' not found
```

## 2. Method 1: Install VS Code using APT (Recommended)

### Step 1: Update Ubuntu

```bash
sudo apt update
```

Install the necessary tools:

```bash
sudo apt install wget gpg apt-transport-https
```

### Step 2: Download Microsoft's repository signing key

```bash
wget -qO- https://packages.microsoft.com/keys/microsoft.asc \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/packages.microsoft.gpg > /dev/null
```

This installs the signing key used to verify packages from Microsoft's repository.

### Step 3: Add the official VS Code repository

Execute:

```bash
echo "deb [arch=amd64,arm64,armhf signed-by=/usr/share/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" \
  | sudo tee /etc/apt/sources.list.d/vscode.list > /dev/null
```

### Step 4: Update the package index

```bash
sudo apt update
```

### Step 5: Install VS Code

```bash
sudo apt install code
```

### Step 6: Verify installation

```bash
code --version
```

You can now launch VS Code:

```bash
code
```

Or open the current directory as a project:

```bash
code .
```

**Congratulations! VS Code is installed.**

Official installation instructions:

[Visual Studio Code on Linux](https://code.visualstudio.com/docs/setup/linux?utm_source=chatgpt.com)

---

## 3. Method 2: Install VS Code using a DEB package

If you prefer a graphical installation, you can download the official `.deb` package.

### Step 1: Download VS Code

Visit the official download page:

[Download Visual Studio Code](https://code.visualstudio.com/download?utm_source=chatgpt.com)

Choose **.deb (Debian, Ubuntu)** and select the appropriate architecture.

Most Intel and AMD laptops use the x64 version.

### Step 2: Install the package

Open a terminal in your Downloads directory:

```bash
cd ~/Downloads
```

Install the downloaded package:

```bash
sudo apt install ./code_*.deb
```

APT will install VS Code and resolve required dependencies.

The installation may also offer to configure Microsoft's APT repository for future updates.

### Step 3: Launch VS Code

```bash
code
```

This method is convenient if you prefer downloading installation packages manually.

---

## 4. Method 3: Install VS Code using Snap

Ubuntu also supports Snap packages.

Install VS Code with:

```bash
sudo snap install code --classic
```

Verify:

```bash
code --version
```

Snap automatically manages application updates.

### Which installation method is better?

| Method | Advantages | Recommendation |
|---|---|---|
| Official APT repository | Integrates with APT and receives updates | ⭐ Recommended |
| DEB package | Easy manual installation | Good |
| Snap | Simple command and automatic updates | Good alternative |

For your Ubuntu development laptop, I recommend **APT**.

You only need one installation method. Avoid installing VS Code through both APT and Snap, as that can create confusion.

---

## 5. Install essential VS Code extensions

After installing VS Code, I recommend adding extensions for your programming languages.

Open VS Code and press:

`Ctrl + Shift + X`

This opens the Extensions panel.

You can search for extensions by name.

Alternatively, install them directly from the terminal.

### Python development

Install Microsoft's Python extension:

```bash
code --install-extension ms-python.python
```

Install Pylance for enhanced Python language support:

```bash
code --install-extension ms-python.vscode-pylance
```

### Java development

Install Microsoft's Java Extension Pack:

```bash
code --install-extension vscjava.vscode-java-pack
```

It includes tools for Java language support, debugging, testing, and Maven integration.

For Spring Boot development:

```bash
code --install-extension vmware.vscode-boot-dev-pack
```

### JavaScript and TypeScript development

VS Code already includes JavaScript and TypeScript language support.

You do not need to install additional extensions for basic development.

However, I recommend ESLint:

```bash
code --install-extension dbaeumer.vscode-eslint
```

And Prettier:

```bash
code --install-extension esbenp.prettier-vscode
```

### Docker development

Install Microsoft's Container Tools extension:

```bash
code --install-extension ms-azuretools.vscode-containers
```

This helps you work with Docker containers, images, and Dockerfiles.

---

## 6. Configure VS Code for Python development

Let's create a Python project.

### Step 1: Create a project directory

```bash
mkdir -p ~/Projects/python-demo
cd ~/Projects/python-demo
```

### Step 2: Create a virtual environment

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

### Step 3: Open VS Code

```bash
code .
```

### Step 4: Select the Python interpreter

Inside VS Code:

1. Press `Ctrl + Shift + P`.
2. Search for `Python: Select Interpreter`.
3. Select the interpreter inside `.venv`.

Its path should resemble:

```text
~/Projects/python-demo/.venv/bin/python
```

Now VS Code can use the Python packages installed in your project's virtual environment.

---

## 7. Configure VS Code for Java development

Since you already installed OpenJDK and Maven, VS Code can also be used for Java development.

First, verify Java:

```bash
java -version
```

Verify Maven:

```bash
mvn -version
```

Then open your Maven project:

```bash
cd ~/JavaProjects/hello-maven
code .
```

VS Code's Java extensions should detect your Maven project by examining `pom.xml`.

You can then edit, compile, test, and debug Java code.

For larger Spring Boot projects, I still recommend IntelliJ IDEA as your primary Java IDE.

---

## 8. Essential VS Code keyboard shortcuts

These shortcuts are especially useful on Ubuntu.

| Shortcut | Function |
|---|---|
| `Ctrl + Shift + P` | Open Command Palette |
| `Ctrl + P` | Quickly open a file |
| `Ctrl + Shift + X` | Open Extensions |
| `Ctrl + Shift + E` | Open Explorer |
| `` Ctrl + ` `` | Open integrated terminal |
| `Ctrl + Shift + F` | Search across files |
| `Ctrl + /` | Toggle line comment |
| `Shift + Alt + F` | Format document |
| `F5` | Start debugging |
| `Ctrl + Shift + G` | Open Source Control |
| `Ctrl + Shift + B` | Run build task |

One particularly useful feature is the **integrated terminal**.

Instead of switching between Ubuntu's terminal and VS Code, you can execute commands directly inside the editor:

```bash
git status
```

```bash
python3 hello.py
```

```bash
node hello.js
```

```bash
mvn clean package
```

---

## 9. My recommended Ubuntu development environment

You have now explored installing the main development tools on Ubuntu.

Here is how they work together:

| Software | Purpose |
|---|---|
| OpenJDK 21 | Java development |
| Maven | Java build and dependency management |
| Python 3 | Python programming and automation |
| pip + venv | Python dependencies and virtual environments |
| Node.js + npm | JavaScript and TypeScript development |
| Git | Version control |
| VS Code | General-purpose code editor |
| IntelliJ IDEA | Java and Spring Boot development |
| Docker | Containerized applications |

### Recommended IDE for each language

| Language | My recommendation |
|---|---|
| Java / Spring Boot | IntelliJ IDEA |
| Python | VS Code |
| JavaScript / TypeScript | VS Code |
| HTML / CSS | VS Code |
| Shell scripting | VS Code |
| YAML / Docker Compose | VS Code |

**My recommendation:** Use IntelliJ IDEA for your Java backend projects and VS Code for Python automation, JavaScript/TypeScript, shell scripts, and Docker configuration.

Both can coexist on Ubuntu without conflicts.

### Quick installation summary

If you want the simplest installation:

```bash
sudo snap install code --classic
```

If you prefer Ubuntu's APT package manager, use the official Microsoft repository instructions in Section 2.

After installation, start VS Code with:

```bash
code .
```

This opens the current directory as a workspace, which is one of the most useful commands for everyday development.
