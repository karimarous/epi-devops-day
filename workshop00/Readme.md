# Prerequisites - Before the Formation

Before starting the formation, make sure your computer has the following tools installed and working.

## 1. Docker and Docker Compose

Install Docker Desktop:

- Windows: https://docs.docker.com/desktop/setup/install/windows-install/
- macOS: https://docs.docker.com/desktop/setup/install/mac-install/
- Linux: https://docs.docker.com/engine/install/

Docker Compose is included with Docker Desktop and Docker Engine installations. Start Docker before continuing.

Verify both tools with:

```bash
docker --version
docker compose version
docker run --rm hello-world
```

The final command must download and run the `hello-world` container successfully. If it fails, restart Docker or Docker Desktop and try again.

## 2. Git

Install Git:

- Windows: https://git-scm.com/download/win
- macOS: https://git-scm.com/download/mac
- Linux: https://git-scm.com/download/linux

Verify the installation:

```bash
git --version
git --help
```

Configure your name and email so Git can record your commits:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global --list
```

## 3. GitHub CLI

Install GitHub CLI (`gh`) for your operating system.

- **Windows (PowerShell)** `winget install --id GitHub.cli --exact`
- **macOS (Homebrew)** `brew install gh`
- **Linux** Follow the package instructions for your distribution. [GitHub CLI Linux installation](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)

Open a new terminal and run:

```bash
gh --version
gh auth login
```

Choose **GitHub.com**, select **HTTPS** for Git operations, and answer **Yes** when asked to authenticate Git with your GitHub credentials. Select **Login with a web browser**, then follow the prompts to enter the one-time code and authorize GitHub CLI with your account. [GitHub CLI login reference](https://cli.github.com/manual/gh_auth_login)

Check that you’re signed in to the account you’ll use for the workshop.

```bash
gh auth status
```

## 4. Visual Studio Code

Install Visual Studio Code:

- https://code.visualstudio.com/download

Verify that VS Code is available from the command line:

```bash
code --version
```

To open the repository in VS Code:

```bash
code .
```

## Pre-formation checklist

Before the first session, confirm that you can:

- [ ] Start Docker or Docker Desktop.
- [ ] Run `docker --version`.
- [ ] Run `docker compose version`.
- [ ] Run `docker run --rm hello-world` successfully.
- [ ] Run `git --version`.
- [ ] Configure Git with your name and email.
- [ ] Run `gh --version`.
- [ ] Sign in with `gh auth login` and confirm your account with `gh auth status`.
- [ ] Run `code --version`.
- [ ] Open your project folder with `code .`.
