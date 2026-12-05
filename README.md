FosholBondhu · Smart Crop Protection Dashboard

Your field. Our focus.FosholBondhu is an interactive, zero-dependency web application prototype designed to help farmers monitor field cameras, manage automated pest and animal deterrence, schedule crop care routines, and analyze pest activity trends in one calm workspace.

✨ Features

Account & Workspace Management: Local Gmail sign-in and registration with customizable farm/workspace profiles.

Overview Dashboard: At-a-glance metrics for active cameras, daily pest detections, harmful vs. beneficial insect counts, and upcoming care routines.

Camera Network: Simulated live-style field previews (Rice paddy, Vegetable patch, Field entrance) with pause/resume monitoring and instant pest detection simulation.

Manual Pest Control: Interactive simulation of field devices (Light trap and Targeted sprayer) with live countdown timers and action history logs.

Automated Schedules: Create, edit, toggle, and simulate repeatable crop care schedules tailored to Bangladesh Standard Time (Asia/Dhaka, UTC+6).

Animal Guard: Boundary deterrence settings (sound, light, and cooldown timers) with simulated boundary detection flows.

Pest Reports & CSV Export: Filterable 7-day and 30-day activity charts, pest category breakdowns, and one-click CSV report downloads.

Offline-First Prototype: Runs 100% in the browser using localStorage—no backend server, database, or external API keys required.

🛠️ Tech Stack

HTML5 (Semantic markup & inline SVG icon sprite system)

CSS3 (Custom properties, CSS Grid/Flexbox, responsive breakpoints)

Vanilla JavaScript (ES6+) (Client-side routing, state management, localStorage persistence, and dynamic SVG charts)

🚀 Getting Started (Run Locally)

Because FosholBondhu uses pure HTML, CSS, and JavaScript with no build tools or external dependencies, you can run it locally in under a minute.

Option 1: Clone with Git

Open your terminal or command prompt and clone this repository:

git clone https://github.com/<your-username>/FosholBondhu.git

Navigate into the project folder:

cd FosholBondhu

Open index.html (or index_2.html) directly in your web browser, or launch it using a local development server (see Running with a Local Server below).

Option 2: Download as a ZIP

Click the green <> Code button at the top of this GitHub repository page.

Select Download ZIP.

Extract the downloaded ZIP folder to your computer.

Double-click index.html (or index_2.html) to open the application in Chrome, Edge, Firefox, or Safari.

Running with a Local Server (Recommended)

If you use VS Code:

Open the extracted FosholBondhu folder in VS Code.

Install the Live Server extension (by Ritwick Dey).

Right-click index.html and select Open with Live Server.

Alternatively, if you have Python installed:

python -m http.server 8000

Then visit http://localhost:8000 in your browser.

📁 Project Structure

FosholBondhu/
├── index.html    # Main HTML structure, SVG icon library, auth screen, and dashboard shell
├── styles.css    # Complete responsive stylesheet, theme variables, and animations
├── app.js        # Application state, simulated data, routing, modals, and event handlers
└── README.md     # Project documentation and setup instructions

💡 Usage Notes

Signing In: On the landing screen, click Register and enter any valid @gmail.com address (e.g., farmer@gmail.com) and a password of at least 6 characters to create a local workspace.

Presentation Speed: In Pest control and Schedules, simulated device durations are compressed so that 1 selected minute = 1 real second for quick demonstrations.

Resetting Data: Click About this prototype in the bottom-left sidebar and select Reset to original demo data at any time to restore the initial sample detections and cameras.
