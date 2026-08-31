<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Marks Tracker (With Local Storage)</title>
    <style>
        :root {
            --bg-color: #f0f2f5;
            --card-bg: #ffffff;
            --text-primary: #1c1e21;
            --text-secondary: #65676b;
            --primary: #1877f2;
            --primary-hover: #166fe5;
            --danger: #e41e3f;
            --success: #42b72a;
            --warning: #f7b928;
            --border: #dadde1;
        }

        [data-theme="dark"] {
            --bg-color: #18191a;
            --card-bg: #242526;
            --text-primary: #e4e6eb;
            --text-secondary: #b0b3b8;
            --primary: #2d88ff;
            --primary-hover: #1c79e6;
            --border: #3e4042;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Helvetica, Arial, sans-serif; }

        body {
            background-color: var(--bg-color);
            color: var(--text-primary);
            padding: 20px;
            transition: background-color 0.3s, color 0.3s;
        }

        .container { max-width: 800px; margin: 0 auto; }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 24px;
            flex-wrap: wrap;
            gap: 10px;
        }

        h1 { font-size: 1.8rem; color: var(--primary); }

        .header-buttons { display: flex; gap: 10px; }

        .theme-btn, .clear-btn {
            background: var(--card-bg);
            border: 1px solid var(--border);
            color: var(--text-primary);
            padding: 8px 16px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 0.9rem;
            font-weight: 600;
        }

        .clear-btn {
            background: var(--danger);
            color: white;
            border: none;
        }
        .clear-btn:hover { opacity: 0.9; }

        .card {
            background: var(--card-bg);
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            border: 1px solid var(--border);
        }

        .form-grid {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr auto;
            gap: 12px;
            align-items: end;
        }

        .form-group { display: flex; flex-direction: column; }

        label { font-size: 0.85rem; font-weight: 600; margin-bottom: 6px; color: var(--text-secondary); }

        input {
            padding: 10px 12px;
            border: 1px solid var(--border);
            border-radius: 6px;
            font-size: 1rem;
            background: var(--bg-color);
            color: var(--text-primary);
            outline: none;
        }

        input:focus { border-color: var(--primary); }

        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 6px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            height: 42px;
        }

        .btn-primary { background: var(--primary); color: white; }
        .btn-primary:hover { background: var(--primary-hover); }

        .btn-danger {
            background: transparent;
            color: var(--danger);
            padding: 6px 12px;
            font-size: 0.85rem;
            border: 1px solid var(--danger);
        }
        .btn-danger:hover { background: rgba(228, 30, 63, 0.1); }

        .stats { display: flex; gap: 20px; margin-bottom: 20px; }
        .stat-card { flex: 1; text-align: center; }
        .stat-value { font-size: 1.8rem; font-weight: bold; color: var(--primary); }
        .stat-label { font-size: 0.9rem; color: var(--text-secondary); }

        table { width: 100%; border-collapse: collapse; margin-top: 10px; }
        th, td { padding: 12px; text-align: left; border-bottom: 1px solid var(--border); }
        th { font-weight: 600; color: var(--text-secondary); font-size: 0.9rem; text-transform: uppercase; }

        .badge { padding: 4px 8px; border-radius: 12px; font-size: 0.8rem; font-weight: bold; color: white; }
        .badge-success { background: var(--success); }
        .badge-warning { background: var(--warning); color: #333; }
        .badge-danger { background: var(--danger); }

        .empty-state { text-align: center; padding: 40px; color: var(--text-secondary); }

        @media (max-width: 600px) {
            .form-grid { grid-template-columns: 1fr; }
            .stats { flex-direction: column; gap: 10px; }
            table, thead, tbody, th, td, tr { display: block; }
            thead tr { position: absolute; top: -9999px; left: -9999px; }
            tr { border: 1px solid var(--border); border-radius: 8px; margin-bottom: 10px; padding: 10px; }
            td { border: none; position: relative; padding-left: 50%; text-align: right; }
            td:before {
                position: absolute; left: 10px; width: 45%; padding-right: 10px; 
                white-space: nowrap; text-align: left; font-weight: bold; content: attr(data-label);
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>📚 Marks Tracker</h1>
            <div class="header-buttons">
                <button class="clear-btn" id="clearAllBtn">🗑️ Clear All Data</button>
                <button class="theme-btn" id="themeToggle">🌙 Dark Mode</button>
            </div>
        </header>

        <!-- Add Marks Form -->
        <div class="card">
            <h2 style="margin-bottom: 16px; font-size: 1.2rem;">Add New Marks</h2>
            <form id="marksForm" class="form-grid">
                <div class="form-group">
                    <label for="subject">Subject Name</label>
                    <input type="text" id="subject" placeholder="e.g., Mathematics" required>
                </div>
                <div class="form-group">
                    <label for="scored">Marks Scored</label>
                    <input type="number" id="scored" placeholder="85" min="0" required>
                </div>
                <div class="form-group">
                    <label for="total">Total Marks</label>
                    <input type="number" id="total" placeholder="100" min="1" required>
                </div>
                <button type="submit" class="btn btn-primary">Add</button>
            </form>
        </div>

        <!-- Statistics -->
        <div class="stats">
            <div class="card stat-card">
                <div class="stat-value" id="totalSubjects">0</div>
                <div class="stat-label">Total Subjects</div>
            </div>
            <div class="card stat-card">
                <div class="stat-value" id="averagePercent">0%</div>
                <div class="stat-label">Overall Average</div>
            </div>
            <div class="card stat-card">
                <div class="stat-value" id="highestMark">0%</div>
                <div class="stat-label">Highest Score</div>
            </div>
        </div>

        <!-- Marks History -->
        <div class="card">
            <h2 style="margin-bottom: 16px; font-size: 1.2rem;">Marks History</h2>
            <div id="tableContainer">
                <table id="marksTable">
                    <thead>
                        <tr>
                            <th>Date</th>
                            <th>Subject</th>
                            <th>Score</th>
                            <th>Percentage</th>
                            <th>Action</th>
                        </tr>
                    </thead>
                    <tbody id="marksBody"></tbody>
                </table>
                <div id="emptyState" class="empty-state" style="display: none;">
                    <p>No marks added yet. Add your first marks above!</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        // ==========================================
        // 1. LOAD DATA FROM LOCAL STORAGE
        // ==========================================
        // When the page opens, we check if 'marksHistory' exists in the browser.
        // If it does, we convert it from text back into an Array. If not, we start empty.
        let marksData = JSON.parse(localStorage.getItem('marksHistory')) || [];

        // --- DOM Elements ---
        const form = document.getElementById('marksForm');
        const marksBody = document.getElementById('marksBody');
        const emptyState = document.getElementById('emptyState');
        const marksTable = document.getElementById('marksTable');
        const themeToggle = document.getElementById('themeToggle');
        const clearAllBtn = document.getElementById('clearAllBtn'); // New button

        // ==========================================
        // 2. SAVE DATA TO LOCAL STORAGE
        // ==========================================
        // This function converts our Array into text and saves it in the browser.
        function saveData() {
            localStorage.setItem('marksHistory', JSON.stringify(marksData));
        }

        function calculatePercentage(scored, total) {
            return ((scored / total) * 100).toFixed(1);
        }

        function getBadgeClass(percentage) {
            if (percentage >= 75) return 'badge-success';
            if (percentage >= 50) return 'badge-warning';
            return 'badge-danger';
        }

        function renderData() {
            marksBody.innerHTML = '';
            
            if (marksData.length === 0) {
                marksTable.style.display = 'none';
                emptyState.style.display = 'block';
            } else {
                marksTable.style.display = 'table';
                emptyState.style.display = 'none';
            }

            let totalPercentage = 0;
            let highest = 0;
            const sortedData = [...marksData].sort((a, b) => new Date(b.date) - new Date(a.date));

            sortedData.forEach((item) => {
                const percent = calculatePercentage(item.scored, item.total);
                totalPercentage += parseFloat(percent);
                if (parseFloat(percent) > highest) highest = parseFloat(percent);

                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td data-label="Date">${new Date(item.date).toLocaleDateString()}</td>
                    <td data-label="Subject">${item.subject}</td>
                    <td data-label="Score">${item.scored} / ${item.total}</td>
                    <td data-label="Percentage"><span class="badge ${getBadgeClass(percent)}">${percent}%</span></td>
                    <td data-label="Action"><button class="btn btn-danger" onclick="deleteMark(${item.id})">Delete</button></td>
                `;
                marksBody.appendChild(tr);
            });

            document.getElementById('totalSubjects').textContent = marksData.length;
            document.getElementById('averagePercent').textContent = marksData.length > 0 ? (totalPercentage / marksData.length).toFixed(1) + '%' : '0%';
            document.getElementById('highestMark').textContent = highest + '%';
        }

        function deleteMark(id) {
            if(confirm('Delete this record?')) {
                marksData = marksData.filter(item => item.id !== id);
                saveData(); // Save the updated array to Local Storage
                renderData();
            }
        }

        // ==========================================
        // 3. EVENT LISTENERS (Adding & Clearing)
        // ==========================================
        
        // Adding a new mark
        form.addEventListener('submit', (e) => {
            e.preventDefault();
            
            const subject = document.getElementById('subject').value.trim();
            const scored = parseFloat(document.getElementById('scored').value);
            const total = parseFloat(document.getElementById('total').value);

            if (scored > total) {
                alert('Marks scored cannot be greater than total marks!');
                return;
            }

            const newMark = {
                id: Date.now(),
                date: new Date().toISOString(),
                subject: subject,
                scored: scored,
                total: total
            };

            marksData.push(newMark);
            saveData(); // Save the updated array to Local Storage
            renderData();
            form.reset();
        });

        // ==========================================
        // 4. CLEAR ALL DATA FROM LOCAL STORAGE
        // ==========================================
        // This allows you to completely wipe the saved data.
        clearAllBtn.addEventListener('click', () => {
            if(confirm('Are you sure you want to delete ALL your marks history? This cannot be undone.')) {
                // Remove the specific key from Local Storage
                localStorage.removeItem('marksHistory'); 
                
                // Reset our internal array to empty
                marksData = []; 
                
                // Update the screen
                renderData(); 
            }
        });

        // Theme Toggle
        themeToggle.addEventListener('click', () => {
            const isDark = document.body.getAttribute('data-theme') === 'dark';
            if (isDark) {
                document.body.removeAttribute('data-theme');
                themeToggle.textContent = '🌙 Dark Mode';
            } else {
                document.body.setAttribute('data-theme', 'dark');
                themeToggle.textContent = '☀️ Light Mode';
            }
        });

        // --- Initialize ---
        renderData();
    </script>
</body>
</html========