# How to Install Node.js on Ubuntu

Node.js is a **JavaScript runtime environment** that allows you to execute JavaScript outside a web browser.

It is widely used for:
- Backend development with JavaScript and TypeScript.
- Frontend development with React, Vue, and Angular.
- Browser automation with Playwright.
- Building REST APIs with Express and NestJS.
- Running JavaScript development tools.

Since you are learning Java, Python, and browser automation, I recommend installing **Node.js using NVM (Node Version Manager)**.

NVM allows you to install and switch between multiple Node.js versions, similar to `pyenv` for Python.

## 1. Check whether Node.js is already installed

Open a terminal (`Ctrl + Alt + T`) and execute:

```bash
node --version
```

Then check npm:

```bash
npm --version
```

If Node.js is not installed, Ubuntu may display:

```text
Command 'node' not found
```

**What is npm?**

npm stands for Node Package Manager. It is used to install JavaScript libraries and development tools.

For example:

```bash
npm install playwright
```

This installs Playwright as a dependency of your JavaScript project.

---

## 2. Choose a Node.js installation method

Ubuntu supports several installation methods.

| Method | Advantages | Recommendation |
|---|---|---|
| APT | Simple, integrated with Ubuntu | Basic usage |
| NVM | Supports multiple Node.js versions | ⭐ Recommended |
| NodeSource APT repository | Provides newer Node.js packages | System-wide installations |
| Official binary | Manual control | Advanced users |

For your development laptop, **NVM is the best choice**.

It allows you to manage different Node.js versions without modifying Ubuntu's system packages.

---

## 3. Install Node.js using NVM (Recommended)

### Step 1: Install curl

First, install `curl`, which downloads files from the internet:

```bash
sudo apt update
sudo apt install curl
```

### Step 2: Install NVM

Run the official NVM installation command:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
```

This command downloads and executes the NVM installation script.

For security, you can download and inspect the script before executing it.

Official documentation: [NVM GitHub Repository](https://github.com/nvm-sh/nvm?utm_source=chatgpt.com)

### Step 3: Activate NVM

After installation, close and reopen your terminal.

Alternatively, if you use Bash:

```bash
source ~/.bashrc
```

Verify NVM:

```bash
nvm --version
```

Expected output:

```text
0.41.0
```

### Step 4: Install Node.js LTS

I recommend installing the latest Long-Term Support version:

```bash
nvm install --lts
```

NVM automatically downloads and installs the latest available LTS release.

Set it as your default:

```bash
nvm alias default 'lts/*'
```

### Step 5: Verify installation

Check Node.js:

```bash
node --version
```

Check npm:

```bash
npm --version
```

You should see version numbers for both.

**Congratulations! Node.js and npm are now installed.**

You do not need to install npm separately when installing Node.js through NVM.

---

## 4. Understand Node.js, npm, and npx

These three tools are closely related.

| Tool | Purpose | Similar tool |
|---|---|---|
| Node.js | Executes JavaScript | Java runtime / Python interpreter |
| npm | Installs and manages packages | Maven / pip |
| npx | Executes commands provided by npm packages | `mvn exec` / `pipx run` (roughly) |
| NVM | Manages Node.js versions | pyenv |

For example:

**Execute JavaScript:**

```bash
node hello.js
```

**Install a library:**

```bash
npm install express
```

**Execute a package command:**

```bash
npx playwright --version
```

---

## 5. Install and manage multiple Node.js versions

One advantage of NVM is that you can install several Node.js versions simultaneously.

For example:

```bash
nvm install 22
nvm install 24
```

List installed versions:

```bash
nvm ls
```

Example output:

```text
       v22.x.x
->     v24.x.x
       default -> lts/*
```

The arrow indicates the currently active version.

Switch to Node.js 22:

```bash
nvm use 22
```

Switch to Node.js 24:

```bash
nvm use 24
```

Switch to the latest installed LTS version:

```bash
nvm use --lts
```

To check available versions:

```bash
nvm ls-remote --lts
```

This is useful when different projects require different Node.js versions.

---

## 6. Test Node.js with Hello World

Create a project directory:

```bash
mkdir -p ~/NodeProjects/hello-node
cd ~/NodeProjects/hello-node
```

Create a JavaScript file:

```bash
nano hello.js
```

Enter:

```javascript
console.log("Hello, Ubuntu!");

const name = "Mike";

console.log(`Hello, ${name}! Welcome to Node.js.`);
```

Save the file.

Execute:

```bash
node hello.js
```

Expected output:

```text
Hello, Ubuntu!
Hello, Mike! Welcome to Node.js.
```

You can also use Node.js interactively.

Execute:

```bash
node
```

Then enter:

```javascript
> 10 + 20
30

> console.log("Hello Node.js")
Hello Node.js
```

Type `.exit` to quit.

---

## 7. Create your first Node.js project

Unlike Java projects using Maven, Node.js projects typically use npm to manage dependencies.

### Step 1: Create a project

```bash
mkdir -p ~/NodeProjects/my-app
cd ~/NodeProjects/my-app
```

### Step 2: Initialize npm

```bash
npm init -y
```

This creates a file named:

```text
package.json
```

It contains project information and dependency definitions.

Example:

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  }
}
```

### Step 3: Install Express

Express is a popular Node.js web framework.

```bash
npm install express
```

After installation, your project directory looks like:

```text
my-app/
├── node_modules/
├── package.json
└── package-lock.json
```

These files and directories have different purposes:

| Item | Purpose |
|---|---|
| `package.json` | Project metadata and dependency requirements |
| `package-lock.json` | Records the resolved dependency tree |
| `node_modules/` | Contains installed dependencies |

You can think of `package.json` as roughly comparable to Maven's `pom.xml`.

---

## 8. Alternative: Install Node.js using APT

If you prefer Ubuntu's package manager, you can install Node.js directly:

```bash
sudo apt update
sudo apt install nodejs npm
```

Verify:

```bash
node --version
npm --version
```

However, the Node.js version available through Ubuntu's repositories may be older than the latest LTS release.

For development, I prefer NVM because it makes version management easier.

**Note:** Avoid mixing APT-installed Node.js and NVM unnecessarily. They can coexist, but you may encounter confusion about which executable is being used.

You can check the active executable with:

```bash
which node
```

With NVM, the path typically resembles:

```text
/home/username/.nvm/versions/node/v24.x.x/bin/node
```

With APT, it typically looks like:

```text
/usr/bin/node
```

---

## 9. Install Playwright using Node.js

Since you are interested in browser automation, Node.js is especially useful for Playwright.

Create a project:

```bash
mkdir -p ~/NodeProjects/playwright-demo
cd ~/NodeProjects/playwright-demo
```

Initialize Playwright:

```bash
npm init playwright@latest
```

Follow the interactive installation instructions.

Playwright can automate Chromium, Firefox, and WebKit browsers.

It supports both JavaScript and TypeScript.

For browser automation, I recommend **Playwright with TypeScript** because it provides excellent type checking and editor support.

---

## 10. Compare Java, Python, and Node.js development environments

Since you are installing all three on Ubuntu, here is a useful comparison:

| Feature | Java | Python | Node.js |
|---|---|---|---|
| Runtime | JVM | Python interpreter | Node.js |
| Package manager | Maven / Gradle | pip | npm |
| Version manager | SDKMAN! / jEnv | pyenv | NVM |
| Project configuration | `pom.xml` | `pyproject.toml` | `package.json` |
| Common backend framework | Spring Boot | Django / FastAPI | Express / NestJS |
| Main language | Java | Python | JavaScript / TypeScript |
| Browser automation | Playwright for Java | Playwright for Python | Playwright for Node.js |

### My recommendation

For your Ubuntu development environment, I suggest:

- **Java 21:** Your primary language for Spring Boot backend development.
- **Python 3:** Automation scripts, web scraping, and file processing.
- **Node.js LTS:** JavaScript/TypeScript development, frontend tooling, and Playwright browser automation.

You can install all three on the same Ubuntu system without problems.

**One important distinction:** For your personal Ubuntu development machine, use NVM. For a production Linux server, especially when deploying with Docker, it is usually better to specify the Node.js version in your Docker image rather than depend on a user's NVM installation.
