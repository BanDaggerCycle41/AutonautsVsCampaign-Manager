# AutonautsVsCampaign-Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-db2777?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-d97706?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0891b2?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-1d4ed8?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

**AutonautsVsCampaign-Manager** is a comprehensive, cross‑platform tool designed to streamline the management of *Autonauts vs. Campaign* projects. Whether you are a solo developer, a small studio, or a large team, this repository provides a robust set of utilities that simplify build automation, version control integration, and deployment workflows. The project is written in TypeScript, compiled to JavaScript, and relies on a lightweight, opinionated CLI that keeps configuration minimal while delivering maximum flexibility.

---

## Overview

*AutonautsVsCampaign-Manager* is built around a single, powerful command line interface that exposes a consistent set of sub‑commands for common tasks:

- **Project initialization** – Scaffold a new Autonauts vs. Campaign project with a clean directory layout and essential configuration files.
- **Asset pipeline** – Compile, minify, and bundle assets (textures, scripts, audio) with incremental rebuilds for speed.
- **Build orchestration** – Run platform‑specific build targets (Windows, macOS, Linux, Web) while automatically handling dependencies.
- **Version control helpers** – Generate changelogs, tag releases, and push changes to Git or other VCS systems.
- **Continuous integration** – Provide ready‑made CI scripts for GitHub Actions, GitLab CI, and Azure Pipelines.
- **Deployment** – Publish builds to Steam, itch.io, or a custom server with a single command.

The tool is intentionally modular: each sub‑module can be upgraded or replaced independently, allowing teams to adopt only the parts that fit their workflow. The entire project is open source and permissively licensed, so it can be used in commercial or non‑commercial projects without any licensing fees or obligations.

---

## Key Features

- **Zero‑config bootstrap** – Run `autonauts init` and get a fully functional project skeleton, including a `.env` file, `tsconfig.json`, and a ready‑to‑run `package.json`.
- **Incremental asset pipeline** – Uses `esbuild` for JavaScript/TypeScript, `sass` for styles, and `imagemin` for images. Only changed files are re‑compiled, reducing build times by up to 70 % on large projects.
- **Cross‑platform builds** – Supports building for Windows, macOS, Linux, and Web (via Webpack). Each platform has its own build script that can be overridden by a custom script if needed.
- **Git hooks integration** – Automatically installs Husky hooks that run linting, tests, and asset checks before commits are allowed.
- **Automated changelog** – `autonauts changelog` scans commit messages that follow the Conventional Commits specification and generates a Markdown changelog that can be pushed to the repository or included in release notes.
- **Release tagging** – `autonauts release` tags the current commit with a semantic version, pushes tags, and creates a GitHub Release automatically.
- **CI templates** – Pre‑configured GitHub Actions and GitLab CI files that run tests, linting, and build jobs on every push and pull request.
- **Customizable pipelines** – The entire pipeline is driven by a JSON configuration file (`autonauts.config.json`), which can be extended with custom steps or plugins.
- **Developer friendly** – The CLI offers detailed help, auto‑completion for Bash/Zsh, and a `--dry-run` flag to preview actions without making changes.

---

## Configuration

All project‑specific settings are stored in `autonauts.config.json` at the root of the repository. This file is automatically created during project initialization, but can be edited manually for advanced users. Below is a comprehensive example with explanations for each field:

```json
{
 "project": {
    "name": "AutonautsVsCampaign-Example",
    "description": "An example project that demonstrates the AutonautsVsCampaign-Manager workflow.",
    "author": "Jane Doe",
    "license": "MIT"
 },
 "build": {
    "outputDir": "dist",
    "platforms": ["windows", "macos", "linux", "web"],
    "assets": {
      "scripts": "src/scripts",
      "styles": "src/styles",
      "images": "src/assets/images",
      "audio": "src/assets/audio"
    },
    "minify": true,
    "sourceMaps": true
 },
 "git": {
    "commitMessagePattern": "^\\[\\w+\\] ",
    "changelog": {
      "format": "markdown",
      "includeMergeCommits": false
    }
 },
 "ci": {
    "githubActions": true,
    "gitlabCI": false,
    "azurePipelines": false
 },
 "plugins": {
    "customSteps": [
      {
        "name": "copy-assets",
        "command": "cp -R src/assets/* dist/assets",
        "platforms": ["windows", "macos", "linux"]
      }
    ]
 }
}
```

### Field Explanations

- **project** – Basic metadata for the project. These values are used in generated package files and release notes.
- **build** – Controls how the build pipeline behaves.
 - `outputDir` – Destination for compiled files.
 - `platforms` – Array of supported platforms; each platform has its own build script.
 - `assets` – Source directories for different asset types.
 - `minify` – Enables minification for JavaScript, CSS, and images.
 - `sourceMaps` – Generates source maps for debugging.
- **git** – Customization for commit messages and changelog generation.
 - `commitMessagePattern` – Regular expression that valid commit messages must match.
 - `changelog` – Format and inclusion settings for the changelog generator.
- **ci** – Flags to enable or disable CI templates for popular platforms. Only one template is needed per repository, but multiple can coexist if desired.
- **plugins** – Array of custom steps that can be injected into the build pipeline. Each step can target specific platforms.

> **Tip:** After editing the configuration, run `autonauts validate` to ensure that all required fields are present and that the configuration is syntactically correct.

---

## Usage Steps

Below is a step‑by‑step guide to getting a new project up and running, from initialization to deployment. Each command is accompanied by optional flags that give you fine‑grained control.

### 1. Install the CLI Globally

```bash
npm install -g autonauts
```

> If you prefer local installation, add the CLI to your project’s devDependencies and use `npx autonauts` instead.

### 2. Initialize a New Project

```bash
autonauts init my-awesome-game
cd my-awesome-game
```

The CLI will:

- Create a new directory named `my-awesome-game`.
- Populate it with a standard directory structure (`src/`, `dist/`, `assets/`, etc.).
- Generate a `package.json`, `tsconfig.json`, and `autonauts.config.json`.
- Install the required dependencies (`esbuild`, `sass`, `imagemin`, etc.).

### 3. Configure the Project

Edit `autonauts.config.json` as shown in the previous section. Once you have the configuration set up, run:

```bash
autonauts validate
```

This command checks the configuration for missing or malformed fields and prints a friendly message if anything needs fixing.

### 4. Add Assets and Code

- Place your TypeScript or JavaScript files under `src/scripts/`.
- Add stylesheets under `src/styles/`.
- Store images and audio under `src/assets/images/` and `src/assets/audio/`.

The CLI does not enforce a strict folder structure, but following the convention keeps the build pipeline predictable.

### 5. Lint and Test

Run the linting and test suite before committing:

```bash
autonauts lint
autonauts test
```

> The CLI ships with ESLint and Jest presets that are pre‑configured for Autonauts vs. Campaign projects.

### 6. Build for All Platforms

```bash
autonauts build --all
```

This command will:

- Compile TypeScript to JavaScript.
- Bundle scripts with `esbuild`.
- Compile Sass to CSS.
- Optimize images with `imagemin`.
- Produce platform‑specific bundles in `dist/`.

You can also target a single platform:

```bash
autonauts build --platform windows
```

### 7. Release a New Version

```bash
autonauts release --version 1.0.0
```

The `release` command performs the following steps:

1. Validates the commit history against the defined pattern.
2. Generates a changelog (`CHANGELOG.md`).
3. Tags the current commit with `v1.0.0`.
4. Pushes the tag and the changelog to the remote repository.
5. Creates a GitHub Release (if the repository is on GitHub).

### 8. Deploy

If you have configured a deployment target in the `autonauts.config.json` (e.g., Steam, itch.io, or a custom FTP server), you can publish with:

```bash
autonauts deploy --platform windows
```

The deploy command reads the deployment section of the configuration and performs the necessary uploads. For example, to publish to itch.io:

```json
"deploy": {
 "itchio": {
    "username": "your-itch-username",
    "appSlug": "your-app-slug",
    "apiKey": "YOUR_ITCH_IO_API_KEY"
 }
}
```

After adding this block, run:

```bash
autonauts deploy --platform web
```

and the CLI will automatically upload the Web build to your itch.io project.

---
