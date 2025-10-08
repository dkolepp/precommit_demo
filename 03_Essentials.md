# Getting Started with pre-commit

## Purpose

[Pre-commit](https://example.com) is a framework for managing and maintaining multi-language pre-commit hooks. It helps you catch common issues in your code before you commit, improving code quality and consistency across your team.

## What You’ll Learn

- How to install and configure pre-commit in your repository
- How to add hooks to automatically check your code
- How to run pre-commit hooks manually and during commits
- How to temporarily skip hooks when needed

## Prerequisites

Before you begin, ensure you have the following installed:

- Git (version control system)
- Python (for running pre-commit)
- Access to your project’s Git repository

## Step-by-Step Setup

1. **Install pre-commit**
   You can install pre-commit using pip:

   ```bash
   pip install pre-commit
   ```

   Alternatively, if you are on macOS, you can install pre-commit using Homebrew:

   ```bash
   brew install pre-commit
   ```

2. **Create a `.pre-commit-config.yaml` file**
   In the root of your repository, create a `.pre-commit-config.yaml` file to define the hooks you want to use. For example:

   ```yaml
   repos:
     - repo: https://github.com/pre-commit/pre-commit-hooks
       rev: v4.4.0
       hooks:
         - id: trailing-whitespace
         - id: end-of-file-fixer
         - id: check-yaml
   ```

   Alternatively, you can generate a sample configuration file with example hooks by running:

   ```bash
   pre-commit sample-config > .pre-commit-config.yaml
   ```

   This command creates a starter config file with example hooks that you can customize to fit your project's needs.

3. **Install the git hook scripts**
   Run the following command to install the pre-commit hooks into your `.git/hooks` directory:

   ```bash
   pre-commit install
   ```

4. **Run hooks manually (optional)**
   You can run all configured hooks against all files manually with:

   ```bash
   pre-commit run --all-files
   ```

5. **Make a commit**
   Now, when you make a git commit, the pre-commit hooks will run automatically and prevent commits that fail the checks.

## Skipping Hooks

If you need to temporarily bypass pre-commit hooks for a commit, you can use the `--no-verify` flag:

```bash
git commit -m "Your commit message" --no-verify
```

Use this option sparingly, as it skips all hooks and can allow problematic code to be committed.

**Note:** You can also deactivate pre-commit hooks entirely by running `pre-commit uninstall`. This removes the hooks from your `.git/hooks` directory. However, be cautious with this approach, as it's easy to forget to reinstall the hooks later using `pre-commit install`, which could result in commits bypassing important checks unintentionally.

## Example Output

Here is an example of what a successful pre-commit run might look like when committing:

```console
Trim Trailing Whitespace.........................................Passed
Fix End of Files.................................................Passed
Check Yaml.......................................................Passed
```

When hooks fail, the error message displayed will vary depending on the type of hook that failed, providing details to help you identify and fix the issue.

## Types of Hooks

Pre-commit supports two main types of hooks that help maintain code quality:

### Error-detecting hook example

These hooks scan your code for issues and return a non-zero exit code if problems are found. When this happens, you must manually fix the errors before you can commit your changes.

Example console output for a failed YAML syntax check:

```console
Check Yaml.......................................................Failed
- hook id: check-yaml
- exit code: 1

path/to/config.yaml:3:5: error: could not find expected ':'
  some_key some_value
      ^
```

### Automatic-fixing hook example

These hooks automatically modify your files to correct detected issues. After they run, you should review the changes made and commit them to your repository.

Example console output where the end-of-file-fixer modifies a file:

```console
Fix End of Files.................................................Failed
- hook id: end-of-file-fixer
- exit code: 1

Fixed missing newline at end of file: path/to/script.py
```

After the hook runs, review the changes made by the hook and commit them:

```bash
git add path/to/script.py
git commit -m "Fix end of file newline"
```

## Next Steps

Now that you have pre-commit set up, you can move on to **Customizing pre-commit** to add more hooks tailored to your project’s needs.
