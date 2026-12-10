<div align="center">

<!-- ===== 顶部动态横幅：齿轮 + 流光标题 + 标语轮播 ===== -->
<svg width="860" height="200" viewBox="0 0 860 200" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="profile banner">
  <defs>
    <linearGradient id="titleGrad" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#00d4ff"/>
      <stop offset="35%" stop-color="#7b2ff7"/>
      <stop offset="70%" stop-color="#ff2d95"/>
      <stop offset="100%" stop-color="#00d4ff"/>
      <animateTransform attributeName="gradientTransform" type="translate" from="-1 0" to="1 0" dur="5s" repeatCount="indefinite"/>
    </linearGradient>
    <linearGradient id="scanGrad" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#00d4ff" stop-opacity="0"/>
      <stop offset="50%" stop-color="#00d4ff" stop-opacity=".55"/>
      <stop offset="100%" stop-color="#00d4ff" stop-opacity="0"/>
    </linearGradient>
  </defs>

  <rect width="860" height="200" rx="20" fill="#0d1117" stroke="#30363d"/>
  <!-- 网格背景 -->
  <g stroke="#1f2430" stroke-width="1">
    <path d="M0 40H860M0 80H860M0 120H860M0 160H860M100 0V200M200 0V200M300 0V200M400 0V200M500 0V200M600 0V200M700 0V200M800 0V200"/>
  </g>

  <!-- 旋转齿轮（机械属性拉满） -->
  <g transform="translate(120,100)">
    <g>
      <circle r="34" fill="none" stroke="url(#titleGrad)" stroke-width="6"/>
      <circle r="12" fill="#0d1117" stroke="url(#titleGrad)" stroke-width="4"/>
      <g stroke="url(#titleGrad)" stroke-width="6" stroke-linecap="round">
        <line x1="0" y1="-46" x2="0" y2="-34"/><line x1="0" y1="34" x2="0" y2="46"/>
        <line x1="-46" y1="0" x2="-34" y2="0"/><line x1="34" y1="0" x2="46" y2="0"/>
        <line x1="-33" y1="-33" x2="-24" y2="-24"/><line x1="24" y1="24" x2="33" y2="33"/>
        <line x1="-33" y1="33" x2="-24" y2="24"/><line x1="24" y1="-24" x2="33" y2="-33"/>
      </g>
      <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="9s" repeatCount="indefinite"/>
    </g>
  </g>

  <!-- 反向旋转的小齿轮 -->
  <g transform="translate(740,100)">
    <g>
      <circle r="22" fill="none" stroke="#7b2ff7" stroke-width="5"/>
      <g stroke="#7b2ff7" stroke-width="5" stroke-linecap="round">
        <line x1="0" y1="-32" x2="0" y2="-22"/><line x1="0" y1="22" x2="0" y2="32"/>
        <line x1="-32" y1="0" x2="-22" y2="0"/><line x1="22" y1="0" x2="32" y2="0"/>
      </g>
      <animateTransform attributeName="transform" type="rotate" from="360" to="0" dur="6s" repeatCount="indefinite"/>
    </g>
  </g>

  <!-- 标题 -->
  <text x="430" y="86" text-anchor="middle" font-family="-apple-system,Segoe UI,Helvetica,Arial" font-size="40" font-weight="800" fill="url(#titleGrad)">Hi, I'm Bigzzh2022</text>

  <!-- 标语轮播（模拟打字机切换） -->
  <g font-family="-apple-system,Segoe UI,Helvetica,Arial" font-size="20" text-anchor="middle">
    <text x="430" y="132" fill="#8b949e" opacity="0">机械 × 代码，从图纸到产品
      <animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.1;0.9;1" dur="9s" repeatCount="indefinite"/>
    </text>
    <text x="430" y="132" fill="#8b949e" opacity="0">Vibe Coding 玩家 · AI 加速造物
      <animate attributeName="opacity" values="0;0;1;1;0" keyTimes="0;0.33;0.43;0.9;1" dur="9s" repeatCount="indefinite"/>
    </text>
    <text x="430" y="132" fill="#8b949e" opacity="0">把重复的事交给机器，把创意留给自己
      <animate attributeName="opacity" values="0;0;1;1;0" keyTimes="0;0.66;0.76;0.9;1" dur="9s" repeatCount="indefinite"/>
    </text>
  </g>

  <!-- 扫描光带 -->
  <rect y="150" width="180" height="3" fill="url(#scanGrad)">
    <animate attributeName="x" from="-180" to="860" dur="3.5s" repeatCount="indefinite"/>
  </rect>
</svg>

<!-- ===== 访客数 ===== -->
<img src="https://komarev.com/ghpvc/?username=Bigzzh2022&color=blueviolet&style=for-the-badge&label=VISITORS" alt="visitors"/>

</div>

<!-- ===== 技术栈跑马灯 ===== -->
<marquee behavior="alternate" scrollamount="7">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="html"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="css"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="js"/>
  <img src="https://img.shields.io/badge/Vue3-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white" alt="vue3"/>
  <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="c"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="python"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="sql"/>
  <img src="https://img.shields.io/badge/MATLAB-E16737?style=for-the-badge&logo=mathworks&logoColor=white" alt="matlab"/>
  <img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" alt="markdown"/>
  <img src="https://img.shields.io/badge/AI%20Coding-10A37F?style=for-the-badge&logo=openai&logoColor=white" alt="ai"/>
</marquee>

## 🛠️ 关于我

- 🔧 机械领域从业者，白天跟结构、图纸、仿真打交道，晚上写代码把想法跑起来
- 🚀 热爱 **Vibe Coding**：用 AI 结对编程，快速把「有点意思」变成「能跑起来」
- 🧰 前端到后端、脚本到数值计算都能上手，喜欢做工具类、自动化类小项目
- 📐 技能横跨机械与软件：MATLAB 做仿真分析，Python 做数据处理，Vue3 做可视化界面
- 🎯 2026 目标：开源 3 个自己真正会用的项目，写清楚文档，别只躺在本地

## 📊 技能雷达

<style>
  .skill{margin:8px 0}
  .skill b{font:600 14px/1.8 -apple-system,"Segoe UI",sans-serif;color:#c9d1d9}
  .bar{height:10px;border-radius:999px;background:#21262d;overflow:hidden}
  .bar i{display:block;height:100%;border-radius:999px;background:linear-gradient(90deg,#00d4ff,#7b2ff7,#ff2d95);animation:grow 1.4s ease-out forwards}
  @keyframes grow{from{width:0}}
</style>

<div class="skill"><b>HTML / CSS / JS</b><div class="bar"><i style="width:90%"></i></div></div>
<div class="skill"><b>Vue3 前端工程</b><div class="bar"><i style="width:82%"></i></div></div>
<div class="skill"><b>Python 自动化 / 数据处理</b><div class="bar"><i style="width:85%"></i></div></div>
<div class="skill"><b>MATLAB 仿真与数值计算</b><div class="bar"><i style="width:78%"></i></div></div>
<div class="skill"><b>C / 嵌入式基础</b><div class="bar"><i style="width:65%"></i></div></div>
<div class="skill"><b>SQL 数据库</b><div class="bar"><i style="width:72%"></i></div></div>
<div class="skill"><b>Markdown 文档 / 知识沉淀</b><div class="bar"><i style="width:95%"></i></div></div>

## 📈 数据面板

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Bigzzh2022&show_icons=true&theme=radical&hide_border=true&count_private=true&title_color=ff2d95&icon_color=00d4ff" alt="stats"/>
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Bigzzh2022&theme=radical&hide_border=true&stroke=00d4ff&ring=ff2d95" alt="streak"/>
  <img src="https://github-profile-trophy.vercel.app/?username=Bigzzh2022&theme=radical&no-frame=true&column=7&margin-w=8" alt="trophy"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Bigzzh2022&layout=compact&theme=radical&hide_border=true&langs_count=8" alt="langs"/>
</div>

## 🐍 贡献蛇（每 6 小时自动更新）

<div align="center">
  <img src="https://raw.githubusercontent.com/Bigzzh2022/Bigzzh2022/output/github-snake.svg" alt="snake"/>
</div>

## 📫 找我聊聊

<div align="center">
  <a href="mailto:2896780219@qq.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="email"/></a>
  <a href="https://github.com/Bigzzh2022"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="github"/></a>
  <a href="https://www.zhihu.com/people/bigzzh"><img src="https://img.shields.io/badge/知乎-0084FF?style=for-the-badge&logo=zhihu&logoColor=white" alt="zhihu"/></a>
  <a href="https://space.bilibili.com/474793777"><img src="https://img.shields.io/badge/Bilibili-00A1D6?style=for-the-badge&logo=bilibili&logoColor=white" alt="bilibili"/></a>
</div>

<div align="center">
  <sub>⚙️ 机械出身 · 代码为乐 · AI 同行 &nbsp;|&nbsp; <img src="https://img.shields.io/badge/Powered%20by-Vibe%20Coding-7b2ff7?style=flat-square" alt="vibe"/></sub>
</div>
