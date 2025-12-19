<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Study Buddy</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
            color: #333;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            overflow: hidden;
        }

        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            padding: 30px;
            background: #f8f9fa;
        }

        .stat-card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }

        .stat-card h3 {
            font-size: 2em;
            color: #667eea;
            margin-bottom: 5px;
        }

        .stat-card p {
            color: #666;
            font-size: 0.9em;
        }

        .main-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            padding: 30px;
        }

        .section {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
        }

        .section h2 {
            margin-bottom: 20px;
            color: #667eea;
            font-size: 1.5em;
        }

        .input-group {
            display: flex;
            gap: 10px;
            margin-bottom: 15px;
        }

        input, select {
            flex: 1;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 1em;
            transition: border 0.3s;
        }

        input:focus, select:focus {
            outline: none;
            border-color: #667eea;
        }

        button {
            padding: 12px 25px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1em;
            font-weight: 600;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        button:active {
            transform: translateY(0);
        }

        .task-list {
            max-height: 400px;
            overflow-y: auto;
        }

        .task-item {
            background: white;
            padding: 15px;
            margin-bottom: 10px;
            border-radius: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateX(-20px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .task-info {
            flex: 1;
        }

        .task-info h4 {
            color: #333;
            margin-bottom: 5px;
        }

        .task-info p {
            font-size: 0.85em;
            color: #666;
        }

        .task-actions {
            display: flex;
            gap: 8px;
        }

        .btn-small {
            padding: 8px 15px;
            font-size: 0.85em;
            background: #667eea;
        }

        .btn-delete {
            background: #ff6b6b;
        }

        .timer-display {
            text-align: center;
            margin: 30px 0;
        }

        .timer-display h1 {
            font-size: 4em;
            color: #667eea;
            font-weight: 300;
            margin-bottom: 20px;
        }

        .timer-controls {
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
        }

        .progress-bar {
            background: #e0e0e0;
            height: 20px;
            border-radius: 10px;
            overflow: hidden;
            margin-top: 10px;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
            transition: width 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 0.75em;
            font-weight: 600;
        }

        .priority-high {
            border-left: 4px solid #ff6b6b;
        }

        .priority-medium {
            border-left: 4px solid #ffd93d;
        }

        .priority-low {
            border-left: 4px solid #6bcf7f;
        }

        .completed {
            opacity: 0.6;
            text-decoration: line-through;
        }

        @media (max-width: 768px) {
            .main-content {
                grid-template-columns: 1fr;
            }

            header h1 {
                font-size: 1.8em;
            }

            .timer-display h1 {
                font-size: 2.5em;
            }
        }

        ::-webkit-scrollbar {
            width: 8px;
        }

        ::-webkit-scrollbar-track {
            background: #f1f1f1;
            border-radius: 10px;
        }

        ::-webkit-scrollbar-thumb {
            background: #667eea;
            border-radius: 10px;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>📚 Study Buddy</h1>
            <p>Organize your study time efficiently</p>
        </header>

        <div class="stats">
            <div class="stat-card">
                <h3 id="totalTasks">0</h3>
                <p>Total Tasks</p>
            </div>
            <div class="stat-card">
                <h3 id="completedTasks">0</h3>
                <p>Completed</p>
            </div>
            <div class="stat-card">
                <h3 id="totalTime">0h 0m</h3>
                <p>Study Time Today</p>
            </div>
        </div>

        <div class="main-content">
            <div class="section">
                <h2>⏱️ Focus Timer</h2>
                <div class="timer-display">
                    <h1 id="timerDisplay">25:00</h1>
                    <div class="timer-controls">
                        <button onclick="startTimer()">Start</button>
                        <button onclick="pauseTimer()">Pause</button>
                        <button onclick="resetTimer()">Reset</button>
                    </div>
                </div>
                <div class="input-group">
                    <input type="number" id="timerMinutes" placeholder="Minutes" value="25" min="1">
                    <button onclick="setCustomTimer()">Set Timer</button>
                </div>
            </div>

            <div class="section">
                <h2>➕ Add Study Task</h2>
                <div class="input-group">
                    <input type="text" id="taskName" placeholder="Task name">
                </div>
                <div class="input-group">
                    <input type="text" id="taskSubject" placeholder="Subject">
                    <select id="taskPriority">
                        <option value="low">Low Priority</option>
                        <option value="medium" selected>Medium Priority</option>
                        <option value="high">High Priority</option>
                    </select>
                </div>
                <div class="input-group">
                    <input type="number" id="taskDuration" placeholder="Duration (mins)" min="1">
                    <button onclick="addTask()">Add Task</button>
                </div>
            </div>

            <div class="section" style="grid-column: 1 / -1;">
                <h2>📋 Study Tasks</h2>
                <div class="task-list" id="taskList">
                    <p style="text-align: center; color: #999;">No tasks yet. Add your first study task above!</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Timer Variables
        let timerInterval;
        let timeLeft = 25 * 60;
        let timerRunning = false;
        let totalStudyTime = 0;

        // Tasks Array
        let tasks = [];

        // Load data from localStorage
        function loadData() {
            const savedTasks = localStorage.getItem('studyTasks');
            const savedTime = localStorage.getItem('totalStudyTime');
            const savedDate = localStorage.getItem('studyDate');

            const today = new Date().toDateString();

            if (savedDate !== today) {
                totalStudyTime = 0;
                localStorage.setItem('studyDate', today);
                localStorage.setItem('totalStudyTime', '0');
            } else if (savedTime) {
                totalStudyTime = parseInt(savedTime);
            }

            if (savedTasks) {
                tasks = JSON.parse(savedTasks);
                renderTasks();
            }

            updateStats();
        }

        // Save data to localStorage
        function saveData() {
            localStorage.setItem('studyTasks', JSON.stringify(tasks));
            localStorage.setItem('totalStudyTime', totalStudyTime.toString());
        }

        // Timer Functions
        function updateTimerDisplay() {
            const minutes = Math.floor(timeLeft / 60);
            const seconds = timeLeft % 60;
            document.getElementById('timerDisplay').textContent = 
                `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
        }

        function startTimer() {
            if (!timerRunning) {
                timerRunning = true;
                timerInterval = setInterval(() => {
                    if (timeLeft > 0) {
                        timeLeft--;
                        totalStudyTime++;
                        updateTimerDisplay();
                        updateStats();
                        saveData();
                    } else {
                        pauseTimer();
                        alert('⏰ Time\'s up! Great study session!');
                    }
                }, 1000);
            }
        }

        function pauseTimer() {
            timerRunning = false;
            clearInterval(timerInterval);
        }

        function resetTimer() {
            pauseTimer();
            const minutes = parseInt(document.getElementById('timerMinutes').value) || 25;
            timeLeft = minutes * 60;
            updateTimerDisplay();
        }

        function setCustomTimer() {
            resetTimer();
        }

        // Task Functions
        function addTask() {
            const name = document.getElementById('taskName').value.trim();
            const subject = document.getElementById('taskSubject').value.trim();
            const priority = document.getElementById('taskPriority').value;
            const duration = parseInt(document.getElementById('taskDuration').value) || 30;

            if (!name || !subject) {
                alert('Please fill in task name and subject');
                return;
            }

            const task = {
                id: Date.now(),
                name,
                subject,
                priority,
                duration,
                completed: false,
                progress: 0
            };

            tasks.unshift(task);
            saveData();
            renderTasks();
            updateStats();

            // Clear inputs
            document.getElementById('taskName').value = '';
            document.getElementById('taskSubject').value = '';
            document.getElementById('taskDuration').value = '';
        }

        function toggleTask(id) {
            const task = tasks.find(t => t.id === id);
            if (task) {
                task.completed = !task.completed;
                task.progress = task.completed ? 100 : 0;
                saveData();
                renderTasks();
                updateStats();
            }
        }

        function deleteTask(id) {
            tasks = tasks.filter(t => t.id !== id);
            saveData();
            renderTasks();
            updateStats();
        }

        function updateProgress(id, value) {
            const task = tasks.find(t => t.id === id);
            if (task) {
                task.progress = parseInt(value);
                task.completed = task.progress === 100;
                saveData();
                renderTasks();
                updateStats();
            }
        }

        function renderTasks() {
            const taskList = document.getElementById('taskList');

            if (tasks.length === 0) {
                taskList.innerHTML = '<p style="text-align: center; color: #999;">No tasks yet. Add your first study task above!</p>';
                return;
            }

            taskList.innerHTML = tasks.map(task => `
                <div class="task-item priority-${task.priority} ${task.completed ? 'completed' : ''}">
                    <div class="task-info">
                        <h4>${task.name}</h4>
                        <p>📖 ${task.subject} • ⏱️ ${task.duration} mins • Priority: ${task.priority.toUpperCase()}</p>
                        <div class="progress-bar">
                            <div class="progress-fill" style="width: ${task.progress}%">
                                ${task.progress}%
                            </div>
                        </div>
                    </div>
                    <div class="task-actions">
                        <button class="btn-small" onclick="updateProgress(${task.id}, ${task.progress + 25})">+25%</button>
                        <button class="btn-small" onclick="toggleTask(${task.id})">
                            ${task.completed ? '↩️' : '✓'}
                        </button>
                        <button class="btn-small btn-delete" onclick="deleteTask(${task.id})">✕</button>
                    </div>
                </div>
            `).join('');
        }

        function updateStats() {
            document.getElementById('totalTasks').textContent = tasks.length;
            document.getElementById('completedTasks').textContent = tasks.filter(t => t.completed).length;
            
            const hours = Math.floor(totalStudyTime / 3600);
            const minutes = Math.floor((totalStudyTime % 3600) / 60);
            document.getElementById('totalTime').textContent = `${hours}h ${minutes}m`;
        }

        // Initialize
        loadData();
        updateTimerDisplay();
    </script>
</body>
</html>
