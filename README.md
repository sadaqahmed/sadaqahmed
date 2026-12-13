git push -u origin main# Creates and publishes the GitHub profile README for sadaqahmed.
# The profile repository must be named exactly: sadaqahmed

$ErrorActionPreference = "Stop"

$GitHubUser = "sadaqahmed"
$RepoName = $GitHubUser
$RepoFullName = "$GitHubUser/$RepoName"
$Desktop = [Environment]::GetFolderPath("Desktop")
$ProjectPath = Join-Path $Desktop "sadaqahmed-profile-readme"
$ReadmePath = Join-Path $ProjectPath "README.md"

Write-Host "`n=== GitHub Profile README setup ===" -Foregrougit push -u origin mainndColor Cyan

# Check required tools.
if (-not (Get-Command git -ErrorAction SilentlyContinue)) {
    throw "Git is not installed or is not on PATH. Install Git for Windows, reopen PowerShell, and run this script again."
}
if (-not (Get-Command gh -ErrorAction SilentlyContinue)) {
    throw "GitHub CLI (gh) is not installed or is not on PATH. Install it with: winget install --id GitHub.cli -e. Reopen PowerShell and run this script again."
}

# Confirm GitHub CLI authentication.
gh auth status *> $null
if ($LASTEXITCODE -ne 0) {
    throw "You are not signed in with GitHub CLI. Run: gh auth login   Then run this script again."
}

# Check whether the profile repository already exists.
gh repo view $RepoFullName --json name *> $null
$RepoExists = ($LASTEXITCODE -eq 0)

if ($RepoExists) {
    Write-Host "Found existing repository: $RepoFullName" -ForegroundColor Green

    $privateStatus = gh repo view $RepoFullName --json isPrivate --jq .isPrivate
    if ($LASTEXITCODE -ne 0) { throw "Could not check the repository visibility." }
    if ($privateStatus -eq "true") {
        $makePublic = Read-Host "This repository is private. A profile README repository must be public. Make it public now? (Y/N)"
        if ($makePublic -notmatch "^(Y|YES)$") {
            throw "Stopped without changing visibility. Make the repository public in GitHub settings, then run this script again."
        }
        gh repo edit $RepoFullName --visibility public --accept-visibility-change-consequences
        if ($LASTEXITCODE -ne 0) { throw "Could not change the repository visibility." }
    }

    if (-not (Test-Path (Join-Path $ProjectPath ".git"))) {
        if (Test-Path $ProjectPath) {
            $items = @(Get-ChildItem -Force $ProjectPath)
            if ($items.Count -gt 0) {
                throw "The folder '$ProjectPath' already exists and is not a Git repository. Rename or move that folder, then run this script again."
            }
            Remove-Item $ProjectPath -Force
        }
        gh repo clone $RepoFullName $ProjectPath
        if ($LASTEXITCODE -ne 0) { throw "Could not clone the existing GitHub repository." }
    }

    Set-Location $ProjectPath
    $origin = git remote get-url origin 2>$null
    if ($LASTEXITCODE -ne 0 -or ($origin -notmatch "github\.com[:/]sadaqahmed/sadaqahmed(\.git)?$")) {
        throw "The local folder exists, but its origin is not sadaqahmed/sadaqahmed. To avoid pushing to the wrong repository, check the folder: $ProjectPath"
    }
}
else {
    Write-Host "The profile repository does not exist yet. It will be created as a public repository." -ForegroundColor Yellow

    if (Test-Path $ProjectPath) {
        if (Test-Path (Join-Path $ProjectPath ".git")) {
            throw "A local Git repository already exists at '$ProjectPath', but the GitHub profile repository was not found. Rename or move this folder to avoid pushing to the wrong repository."
        }
        $items = @(Get-ChildItem -Force $ProjectPath)
        if ($items.Count -gt 0) {
            throw "The folder '$ProjectPath' already exists and is not empty. Rename or move it, then run this script again."
        }
    }
    else {
        New-Item -ItemType Directory -Path $ProjectPath -Force | Out-Null
    }

    Set-Location $ProjectPath
    git init
    if ($LASTEXITCODE -ne 0) { throw "Git initialization failed." }
    git branch -M main
}

# README content.
$Readme = @'
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,100:2c5364&height=220&section=header&text=Sadaq%20Ahmed&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Software%20Developer%20%7C%20Data%20Analyst%20%7C%20Somali&descAlignY=58&descSize=20" alt="Sadaq Ahmed profile banner" />
  <br />
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=24&pause=1000&color=2C5364&center=true&vCenter=true&width=600&lines=Computer+Science+Student;Software+Developer+from+Somalia;Building+Haluul.com;Learning+something+new+every+day" alt="Typing introduction" />
</div>

---

### 👋 About me

I'm **Sadaq Ahmed**, a Somali software developer and data analyst. I'm currently pursuing a **Bachelor's degree in Computer Science** at **Guilin University of Electronic Technology**.

I started learning programming and data analysis independently, then developed those skills further through my degree. I enjoy building practical software and learning by creating real projects, including [**Haluul.com**](https://haluul.com/), which I built from the ground up.

- 🌱 Currently deepening my skills in backend development and data analysis
- 🎓 B.Sc. Computer Science student at Guilin University of Electronic Technology
- 💻 Built and shipped [Haluul.com](https://haluul.com/)
- 📊 Interested in turning data into useful, practical insights
- 🌍 From Somalia, currently studying in China

---

### 🛠️ Languages & Tools

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code" />
</p>

---

### 📈 GitHub Stats

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=sadaqahmed&show_icons=true&theme=tokyonight&hide_border=true" alt="Sadaq Ahmed's GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sadaqahmed&layout=compact&theme=tokyonight&hide_border=true" alt="Most used programming languages" />
</div>

---

### 🚀 Featured project

**[Haluul.com](https://haluul.com/)** — a web application I designed and built myself.

---

### 📫 Reach me

- **Email:** [support@haluul.com](mailto:support@haluul.com)
- **Website:** [haluul.com](https://haluul.com/)

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=100&section=footer" alt="Profile footer banner" />
</div>
'@

Set-Content -Path $ReadmePath -Value $Readme -Encoding UTF8

# Set a local Git identity if one is not already configured.
$name = git config user.name
if ([string]::IsNullOrWhiteSpace($name)) {
    git config --local user.name "Sadaq Ahmed"
}

$email = git config user.email
if ([string]::IsNullOrWhiteSpace($email)) {
    $email = Read-Host "Enter your GitHub noreply email (or the email you use for Git commits)"
    if ([string]::IsNullOrWhiteSpace($email)) {
        throw "A Git commit email is required. Run git config --global user.email `"your-email`" and try again."
    }
    git config --local user.email $email
}

git add README.md
if ($LASTEXITCODE -ne 0) { throw "Could not stage README.md." }

git diff --cached --quiet
$hasChanges = ($LASTEXITCODE -ne 0)

if ($hasChanges) {
    git commit -m "Create GitHub profile README"
    if ($LASTEXITCODE -ne 0) { throw "Git commit failed. Check the Git identity shown above and try again." }
}
else {
    Write-Host "README.md is already up to date; no new commit is needed." -ForegroundColor Yellow
}

if ($RepoExists) {
    $branch = git branch --show-current
    git push -u origin $branch
    if ($LASTEXITCODE -ne 0) { throw "Push failed. Check your GitHub permissions and repository branch." }
}
else {
    gh repo create $RepoFullName --public --description "Sadaq Ahmed - GitHub profile README" --source . --remote origin --push
    if ($LASTEXITCODE -ne 0) { throw "GitHub repository creation or push failed." }
}

Write-Host "`nSUCCESS: README.md has been created and pushed." -ForegroundColor Green
Write-Host "Local file: $ReadmePath"
Write-Host "GitHub profile: https://github.com/$GitHubUser"

if (Get-Command code -ErrorAction SilentlyContinue) {
    code $ProjectPath
    Write-Host "Opening the project in Visual Studio Code..." -ForegroundColor Cyan
}
else {
    Write-Host "VS Code command 'code' was not found in PATH. Open this folder manually: $ProjectPath" -ForegroundColor Yellow
}

gh repo view $RepoFullName --web
