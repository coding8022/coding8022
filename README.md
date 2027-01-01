<div align="center">

<a href="https://github.com/coding8022">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=48&duration=2500&pause=900&color=39D353&center=true&vCenter=true&width=650&height=90&lines=MD+SAHIL;Web+Developer" alt="Animated name: MD SAHIL"/>
</a>

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:07140b,50:073b20,100:00c853&height=130&section=header&fontSize=1&fontColor=ffffff" width="100%" />

### Building for the web, one commit at a time.

<a href="https://github.com/coding8022">
  <img src="https://img.shields.io/badge/GitHub-coding8022-161b22?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>
<a href="mailto:mdsahil7860md@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-Contact-ea4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/>
</a>

</div>

---

## ◈ Who Am I?

Hey! I'm **Md Sahil**, a Class 10 student who enjoys learning programming and building things for the web.

- 💻 Interested in web development and Python.
- 🌱 Learning, practising, and improving my coding skills.
- 🛠️ I enjoy turning ideas into small projects.
- 🎯 My goal is to keep learning and build better projects step by step.

---

## ◈ Tech Stack

<div align="center">
<img src="https://skillicons.dev/icons?i=html,css,js,python,git,github,vscode&theme=dark" alt="HTML, CSS, JavaScript, Python, Git, GitHub and VS Code"/>
</div>

---

## ◈ GitHub Activity

<div align="center">

<img src="https://raw.githubusercontent.com/coding8022/coding8022/output/github-contribution-grid-snake-dark.svg" alt="Animated GitHub contribution snake" width="100%"/>

<img src="https://github-readme-stats.vercel.app/api?username=coding8022&show_icons=true&hide_border=true&bg_color=0d1117&title_color=39d353&icon_color=39d353&text_color=c9d1d9" height="165" alt="GitHub stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=coding8022&layout=compact&hide_border=true&bg_color=0d1117&title_color=39d353&text_color=c9d1d9" height="165" alt="Most used languages"/>

<img src="https://streak-stats.demolab.com?user=coding8022&hide_border=true&background=0D1117&ring=39D353&fire=39D353&currStreakLabel=39D353&sideLabels=C9D1D9&dates=8B949E" width="95%" alt="GitHub contribution streak"/>

</div>

---

## ◈ My Projects

- [Python Basics](https://github.com/coding8022/python-basics)
- [Game.py](https://github.com/coding8022/game.py)
- [My Portfolio](https://github.com/coding8022/My-portfolio)
- [Spider-Man](https://github.com/coding8022/spiderman)
- [My Spider-Man](https://github.com/coding8022/my-spiderman)

---

<div align="center">

### Thanks for visiting my profile! 🌱

**Keep learning. Keep building. Keep growing.**

</div>


name: Generate contribution snake

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  generate:
    permissions:
      contents: write
    runs-on: ubuntu-latest
    timeout-minutes: 5

    steps:
      - name: Generate snake animation
        uses: Platane/snk@v3
        with:
          github_user_name: coding8022
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark&color_snake=39d353

      - name: Publish animation to output branch
        uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
