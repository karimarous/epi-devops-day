# Lab 01 — Project setup

## 1. Create your workshop folder

Open Git Bash on Windows or a terminal on macOS or Linux where you want to keep your workshop files. Create a folder named `epi-devops-day` and enter it.

```bash
mkdir epi-devops-day
cd epi-devops-day
```

## 2. Create your GitHub repository

1. Sign in to GitHub and select **New repository**.
2. Set **Repository name** to `epi-devops-day-project` and choose `private` visibility.
3. Turn on **Add README**, then select **Create repository**. [GitHub repository quickstart](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories)
## 3. Connect to Github

1. Run the following command

```bash
gh auth login
```

2. Choose `Github.com` and press `Enter`
3. Choose `HTTPS` and press `Enter`
4. In `Authenticate Git with your GitHub credentials? (Y/n) type` type `Y` and press `Enter`
5. Choose `Login with a web browser` and press `Enter`
6. Copy the code and press `Enter` 
7. Copy the code in the `Chrome tab` that will pop-up

## 3. Clone the app and your new repository

Run these commands from the workshop folder you created in Step 1. Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

```bash
git clone https://github.com/karimarous/epi-devops-day-app.git
git clone https://github.com/your-github-username/epi-devops-day-project.git
```

For example, this how I will clone the repo that I have created
```bash
git clone https://github.com/karimarous/epi-devops-day-project.git
```

After cloning, your workshop folder should look like this.

```text
epi-devops-day/                  (workshop folder)
├── epi-devops-day-app/   (shared app clone)
└── epi-devops-day-project/       (your personal GitHub clone)
```

## 4. Copy the app files and push to GitHub

Run these commands from the folder containing both clones, before installing dependencies. `find` selects the files and folders at the top level of the app clone, including hidden files such as `.gitignore`. `cp -R` copies them into `epi-devops-day-project`, skipping the app's `.git` folder. The app's `README.md` replaces the starter README, which remains in the initial commit.

```bash
find epi-devops-day-app -mindepth 1 -maxdepth 1 ! -name .git -exec cp -R {} epi-devops-day-project/ \;
cd epi-devops-day-project
git status --short
```

Review the listed changes, then commit and push them to your repository.

```bash
git add --all
git commit -m "Add workshop application"
git push
```

Refresh your GitHub repository and check that `package.json`, `src/`, and the app's `README.md` appear at the root.

## 5. Run the application locally

From your `epi-devops-day-project` clone, install the app's dependencies and start the development server.

```bash
npm install
npm run dev
```

Open the local URL printed by Astro, usually `http://localhost:4321`. Keep the terminal open while using the app and press `Ctrl+C` to stop the server.

