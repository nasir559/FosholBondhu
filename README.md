<div align="center">

<!-- Custom SVG Brand Emblem matching FosholBondhu's Forest Green & Lime aesthetic --> <svg width="72" height="72" viewBox="0 0 40 40" xmlns="http://www.w3.org/2000/svg"> <rect width="40" height="40" rx="12" fill="#173d30"/> <path d="M11 13c15-4 23 2 16 12-8 8-18-1-16-12Z" fill="#c5dc9c"/> <path d="m13 28 12-12" stroke="#ffffff" stroke-width="2.2" stroke-linecap="round"/> </svg>

🌿 FosholBondhu

Your field. Our focus.

A calm, intelligent crop-protection workspace built to give farmers peace of mind and healthier harvests.

<p> <img src="https://img.shields.io/badge/HTML5-Semantic-173d30?style=for-the-badge&logo=html5&logoColor=c5dc9c" alt="HTML5" /> <img src="https://img.shields.io/badge/CSS3-Responsive_Grid-224f3c?style=for-the-badge&logo=css3&logoColor=c5dc9c" alt="CSS3" /> <img src="https://img.shields.io/badge/JavaScript-Zero_Dependencies-173d30?style=for-the-badge&logo=javascript&logoColor=c5dc9c" alt="JavaScript" /> <img src="https://img.shields.io/badge/Timezone-BST_(UTC+6)-446452?style=for-the-badge" alt="Bangladesh Standard Time" /> </p>

Explore Features • Run Locally in 30 Seconds • Interactive Demo Tips

</div>

🌱 Why FosholBondhu?

Farming is hard enough without noisy, complicated software. FosholBondhu ("Friend of the Harvest") brings field monitoring, automated pest deterrence, boundary animal protection, and crop insights together into one serene, easy-to-read dashboard.

100% Browser-Native Prototype: No servers to spin up, no databases to configure, and no API keys required. Just open the page and watch your digital farm come to life.

✨ What Makes FosholBondhu Special?

<table> <tr> <td width="50%" valign="top"> <h3>📷 Live-Style Field Cameras</h3> Monitor your <strong>North Paddy Field</strong>, <strong>East Vegetable Patch</strong>, and <strong>South Gate</strong> with custom illustrated scenes, live BST clocks, and one-click simulated pest detections. </td> <td width="50%" valign="top"> <h3>🪲 Smart Pest Control & Schedules</h3> Trigger <strong>Light Traps</strong> or <strong>Targeted Sprayers</strong> on demand, or build repeatable weekly care routines tailored to Bangladesh Standard Time. </td> </tr> <tr> <td width="50%" valign="top"> <h3>🛡️ Gentle Animal Guard</h3> Protect field boundaries from wandering cattle, goats, or deer using configurable <strong>sound and light deterrents</strong> with smart cooldown timers. </td> <td width="50%" valign="top"> <h3>📊 Insightful Reports & CSV Export</h3> Spot peak activity hours, separate harmful pests from beneficial insects (like ladybird beetles), and export clean <strong>CSV reports</strong> in a single click. </td> </tr> </table>

🚀 Run It Locally in 30 Seconds

Want to try FosholBondhu on your own machine? Choose whichever path feels easiest:

> [!TIP]
> ### ⭐ Option A: Run with a Local Server *(Recommended)*
> Use any lightweight local server below so ES modules, local storage, and routing behave cleanly.
>
> | Method | Command / Action | Best For |
> | :--- | :--- | :--- |
> | **VS Code** | Right-click `index.html` → **Open with Live Server** *(via Live Server extension)* | Fastest 1-click setup |
> | **Python 3** | `python -m http.server 5500` | No extensions needed |
> | **Node.js** | `npx serve .` | Node/npm workflows |
>
> Once started, open **`http://localhost:5500`** *(or the port printed in your terminal)* in your browser.


💻 Option B: Clone with Git

# 1. Clone the repository
git clone https://github.com/<your-username>/FosholBondhu.git

# 2. Enter the project folder
cd FosholBondhu

# 3. Open in your default browser (Windows PowerShell)
start index.html

<details> <summary><b>🔌 Want a live-reloading local server? (VS Code / Python)</b></summary> <br>

VS Code Live Server: Open the folder in VS Code, right-click index.html, and choose Open with Live Server.

Python One-Liner: Run python -m http.server 8000 in the project directory, then visit http://localhost:8000.

</details>

🎮 Tips for Exploring the Demo

Once you open the app, try these quick interactions to see everything in action:

Create Your Farm Profile: On the welcome screen, switch to Register, enter any @gmail.com address (e.g. nasir@gmail.com), pick a password (6+ characters), and name your farm.

Simulate a Pest Sighting: Open Cameras, click any field preview, and hit Demo detection to watch the charts and activity feed update immediately.

Test Presentation Speed: In Pest control or Schedules, start a device action — 1 simulated minute runs in 1 real second so you never have to wait around during a demo!

Fresh Start Anytime: Need to reset your changes? Click About this prototype in the bottom-left sidebar and select Reset to original demo data.

🗂️ Inside the Project

FosholBondhu/
├── 📄 index.html    → App shell, login gatekeeper, and inline SVG icon sprite
├── 🎨 styles.css    → Forest-green & paper theme, responsive layouts, and animations
├── ⚙️ app.js        → State engine, simulated field data, SVG charts, and routing
└── 📖 README.md     → You are reading it!