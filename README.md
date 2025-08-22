<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Tutor Web App</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Comic+Neue:wght@400;700&display=swap" rel="stylesheet">
<style>
  body { font-family: 'Comic Neue', Arial, sans-serif; margin: 0; padding: 0; background: linear-gradient(to right, #4facfe, #00f2fe); }
  header { background: rgba(255,255,255,0.9); padding: 20px; text-align: center; border-bottom: 2px solid #ccc; }
  nav { margin-top: 10px; }
  nav a { margin: 0 15px; text-decoration: none; color: #333; font-weight: bold; transition: 0.3s; }
  nav a:hover { color: #4CAF50; }
  h1, h2 { color: #333; text-align: center; }
  .container { padding: 20px; max-width: 900px; margin: 20px auto; background: rgba(255,255,255,0.95); border-radius: 20px; box-shadow: 0 8px 25px rgba(0,0,0,0.2); }
  input, select, button, textarea { padding: 12px; margin: 8px 0; width: 100%; border-radius: 12px; border: 1px solid #ccc; font-size: 1em; }
  button { cursor: pointer; background-color: #4CAF50; color: white; border: none; transition: 0.3s; font-weight: bold; }
  button:hover { background-color: #45a049; }
  #answer, #class-progress, #login-section, #teacher-panel, #analytics-panel { margin-top: 20px; padding: 20px; border-radius: 15px; }
  #teacher-panel, #analytics-panel { display: none; }
  .correct { color: green; font-weight: bold; }
  .incorrect { color: red; font-weight: bold; }
  canvas { max-width: 100%; height: auto; }
  .icon { width: 40px; vertical-align: middle; margin-right: 8px; }
  .header-icon { position: absolute; top: -20px; left: 20px; width: 60px; }
</style>
</head>
<body>
<header>
  <h1>AI Tutor Web App</h1>
  <nav>
    <a href="#login-section">Home</a>
    <a href="#student-section">Student</a>
    <a href="#teacher-panel">Teacher</a>
    <a href="#analytics-panel">Analytics</a>
  </nav>
</header>

<div class="container" id="login-section">
  <h2>Login / Sign Up</h2>
  <input type="text" id="username" placeholder="Username">
  <select id="role">
    <option value="student">Student</option>
    <option value="teacher">Teacher</option>
  </select>
  <button onclick="login()">Login / Sign Up</button>
</div>

<div class="container" id="student-section" style="display:none;">
  <h2>Student Dashboard</h2>
  <label for="grade">Select Grade Level:</label>
  <select id="grade"></select>
  <label for="subject">Select Subject:</label>
  <select id="subject">
    <option value="Math">Math</option>
    <option value="Science">Science</option>
    <option value="English">English</option>
    <option value="Social Studies">Social Studies</option>
  </select>
  <label for="plan">Learning Plan:</label>
  <select id="plan"></select>
  <input type="text" id="question" placeholder="Ask a question...">
  <button onclick="askAI()">Ask AI</button>
  <div id="answer"></div>
  <div id="class-progress">
    <strong>Class Progress:</strong>
    <ul id="progress-list"></ul>
  </div>
</div>

<div class="container" id="teacher-panel">
  <h2>Teacher Dashboard</h2>
  <label for="custom-grade">Set Class Grade Level:</label>
  <select id="custom-grade"></select>
  <label for="student-select">Select Student:</label>
  <select id="student-select"></select>
  <label for="custom-plan">Assign / Change Learning Plan:</label>
  <select id="custom-plan">
    <option value="Beginner">Beginner</option>
    <option value="Intermediate">Intermediate</option>
    <option value="Advanced">Advanced</option>
  </select>
  <label for="custom-question">Assign Custom Question:</label>
  <textarea id="custom-question" placeholder="Enter question for student..."></textarea>
  <button onclick="assignQuestion()">Assign to Student</button>
  <button onclick="viewClass()">View Class Progress</button>
  <button onclick="showAnalytics()">View Analytics Dashboard</button>
</div>

<div class="container" id="analytics-panel">
  <h2>Analytics Dashboard</h2>
  <canvas id="analyticsChart"></canvas>
</div>

<script>
// (All previous JS code remains unchanged)
</script>
</body>
</html>
# Ai-tutor
