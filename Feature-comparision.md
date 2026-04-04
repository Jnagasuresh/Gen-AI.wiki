
In this wiki, I would like to compare the features in various languages. Eg: there is virtual environment in python, but .net handles it differently.

## Python .venv

A **virtual** environment is an isolated Python installation that has its own set of packages, separate from the global Python installation and other virtual environments. It solves the classic "dependency hell" problem

# Create a virtual environment
```
python -m venv myenv
```

# Activate it
```
myenv\Scripts\activate           # Windows
```

# Now install packages — they go ONLY into this env
```
pip install requests==2.0
```
# Deactivate when done
deactivate

## How the Same Problem is Solved in .NET and TypeScript
The core problem is the same everywhere: isolate dependencies per project. But the solutions differ in approach:

| Concern | Python | TypeScript/Node | .NET |
|---------|--------|-----------------|------|
| **Isolation unit** | Virtual environment folder | `node_modules/` folder | NuGet package cache + project file |
| **Manifest file** | `requirements.txt` / `pyproject.toml` | `package.json` | `.csproj` |
| **Lock file** | `pip freeze` / `poetry.lock` | `package-lock.json` / `yarn.lock` | `packages.lock.json` |
| **Package manager** | pip, poetry, uv | npm, yarn, pnpm | dotnet CLI / NuGet |
| **Activation step needed?** | ✅ Yes (explicit) | ❌ No (automatic) | ❌ No (automatic) |


## UV
`uv` is a modern, extremely fast Python package manager and project tool built by Astral (same team behind the ruff linter), written in Rust. It's a drop-in replacement for pip but does much more.

### 💠 <span style="color:green">Check UV Installed </span>

```
UV --version
```

### 💠 Install UV (if not installed)

```
pip install uv
```

### 🔹 Initialize Project
```
uv init
```





