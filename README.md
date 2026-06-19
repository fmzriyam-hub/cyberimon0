### —͟͟͞͞𝐄𝐌𝐎𝐍 𝐁𝐎𝐒𝐒  🌺  
  
❖ **`A Messenger Multi Device Bot To Take Your Messenger To Another Level!`**   
  
<!-- Typing Animation -->
<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&size=22&duration=3000&pause=1000&color=00A8FF&center=true&vCenter=true&width=500&lines=Assalamualaikum+Everyone!;Welcome+To+SHAHADAT+CHAT+BOT+Fork!" />
</p>

<!-- Image -->
<p align="center">
  <img src="https://imgur.com/a/ST5OcCL" width="300">
</p>

<!-- COLORED + BOLD TITLE (NO ANIMATION) -->
<p align="center" style="font-family: 'Segoe UI', sans-serif; font-weight: bold;">

  <!-- SHAHADAT CHAT BOT -->
  <span style="font-size: 32px; font-weight: 700; color:#00A8FF;">
    EMON BOSS BOT
  </span>
  <br>

  <!-- Developed By -->
  <span style="font-size: 22px; font-weight: 700; color:#FF8A00;">
    Developed By EMON BOSS
  </span>

</p>
<!-- ========== CLEAN PREMIUM BADGE SECTION ========== -->

<div align="center">

  <!-- ⭐ Fork -->
  <img src="https://img.shields.io/github/forks/shahadat-sahu/SHAHADAT-CHAT-BOT?style=for-the-badge" alt="Forks">

  <!-- ⭐ Stars -->
  <img src="https://img.shields.io/github/stars/shahadat-sahu/SHAHADAT-CHAT-BOT?style=for-the-badge" alt="Stars">

  <!-- ⭐ Fork Views -->
  <img src="https://komarev.com/ghpvc/?username=shahadat-sahu&label=Fork%20Views&color=blueviolet&style=for-the-badge" alt="Fork Views">


  <!-- ⭐ Original Repository -->
  <a href="https://github.com/shahadat-sahu/SHAHADAT-CHAT-BOT">
    <img src="https://img.shields.io/badge/ORIGINAL%20REPOSITORY-black?style=for-the-badge&logo=github&logoColor=white" alt="Original Repo">
  </a>

</div>

<!-- ========== END CLEAN SECTION ========== -->

### <br>   ❖ DEPLOY_WORKFLOWS ❖
```
name: Node.js CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20.x]
        # See supported Node.js release schedule at https://nodejs.org/en/about/releases/

    steps:
    # Step to check out the repository code
    - uses: actions/checkout@v2

    # Step to set up the specified Node.js version
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v2
      with:
        node-version: ${{ matrix.node-version }}

    # Step to install dependencies
    - name: Install dependencies
      run: npm install

    # Step to run the bot with the correct port
    - name: Start the bot
      env:
        PORT: 8080
      run: npm start
```

___
## HOW TO US THIS PROJECT 🚀

[![Watch Tutorial](https://img.shields.io/badge/%20%20%20%20%20WATCH%20FULL%20TUTORIAL%20%20%20%20%20-YOUTUBE-red?logo=youtube&logoColor=white&style=for-the-badge)](https://youtu.be/blg0O7IgcrA?si=vpz42AK06uIblLN9)

Click the image above to watch the step-by-step tutorial on YouTube.

<br>

<p align="center">

  <!-- ⭐ Fork Button -->
  <a href="https://github.com/shahadat-sahu/SHAHADAT-CHAT-BOT/fork">
    <img 
