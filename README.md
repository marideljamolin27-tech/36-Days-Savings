<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>36 Days Ipon Challenge</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: #f8f9fa;
            color: #343a40;
            min-height: 100vh;
            padding: 1rem;
        }

        .wrapper {
            max-width: 500px;
            margin: 2rem auto;
            background: white;
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.08);
            overflow: hidden;
        }

        /* Auth Section */
        .auth-container {
            padding: 2.5rem 2rem;
            display: block;
        }

        .auth-header {
            text-align: center;
            margin-bottom: 2rem;
        }

        .auth-header h1 {
            color: #2c3e50;
            font-size: 1.8rem;
        }

        .auth-tabs {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1.5rem;
        }

        .auth-tab {
            flex: 1;
            padding: 0.8rem;
            border: none;
            border-radius: 8px;
            background: #e9ecef;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .auth-tab.active {
            background: #3498db;
            color: white;
        }

        .auth-form {
            display: none;
            flex-direction: column;
            gap: 1rem;
        }

        .auth-form.active {
            display: flex;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 0.3rem;
        }

        .form-group label {
            font-size: 0.9rem;
            color: #495057;
        }

        .form-input {
            padding: 0.9rem 1rem;
            border: 1px solid #dee2e6;
            border-radius: 8px;
            font-size: 1rem;
            transition: border-color 0.3s;
        }

        .form-input:focus {
            outline: none;
            border-color: #3498db;
            box-shadow: 0 0 0 3px rgba(52,152,219,0.1);
        }

        .submit-btn {
            padding: 0.9rem;
            border: none;
            border-radius: 8px;
            background: #3498db;
            color: white;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: background 0.3s;
        }

        .submit-btn:hover {
            background: #2980b9;
        }

        /* Dashboard Section */
        .dashboard-container {
            padding: 2rem;
            display: none;
        }

        .logout-btn {
            background: #e74c3c;
            color: white;
            border: none;
            padding: 0.6rem 1.2rem;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 0.5rem;
            float: right;
            transition: background 0.3s;
        }

        .logout-btn:hover {
            background: #c0392b;
        }

        .days-header {
            clear: both;
            margin: 2rem 0 1.5rem;
            text-align: center;
        }

        .days-header h2 {
            color: #2c3e50;
            font-size: 1.5rem;
        }

        .days-grid {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            gap: 0.8rem;
        }

        .day-btn {
            padding: 1rem;
            border: 2px solid #3498db;
            border-radius: 8px;
            background: white;
            color: #3498db;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .day-btn:hover, .day-btn.selected {
            background: #3498db;
            color: white;
        }

        /* Savings Modal */
        .savings-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            justify-content: center;
            align-items: center;
            z-index: 100;
        }

        .modal-card {
            background: white;
            border-radius: 16px;
            width: 90%;
            max-width: 400px;
            padding: 2rem;
            position: relative;
        }

        .close-modal {
            position: absolute;
            top: 1rem;
            right: 1.5rem;
            font-size: 1.8rem;
            color: #6c757d;
            cursor: pointer;
            transition: color 0.3s;
        }

        .close-modal:hover {
            color: #212529;
        }

        .modal-header {
            text-align: center;
            margin-bottom: 1.5rem;
        }

        .modal-header h3 {
            color: #2c3e50;
            font-size: 1.4rem;
        }

        .mode-selector {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1.8rem;
        }

        .mode-btn {
            flex: 1;
            padding: 0.7rem;
            border: 1px solid #dee2e6;
            border-radius: 8px;
            background: #e9ecef;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .mode-btn.active {
            background: #3498db;
            color: white;
            border-color: #3498db;
        }

        .savings-display {
            text-align: center;
            padding: 1.5rem;
            border: 3px dashed #3498db;
            border-radius: 12px;
        }

        .savings-amount {
            font-size: 2.2rem;
            font-weight: 700;
            color: #27ae60;
        }
    </style>
</head>
<body>
    <div class="wrapper">
        <!-- Authentication Section -->
        <div class="auth-container" id="authSection">
            <div class="auth-header">
                <h1>36 Days Ipon Challenge</h1>
            </div>

            <div class="auth-tabs">
                <button class="auth-tab active" id="loginTab">Log In</button>
                <button class="auth-tab" id="signupTab">Sign Up</button>
            </div>

            <!-- Login Form -->
            <form class="auth-form active" id="loginForm">
                <div class="form-group">
                    <label for="loginEmail">Email Address</label>
                    <input type="email" id="loginEmail" class="form-input" placeholder="Enter your email" required>
                </div>
                <div class="form-group">
                    <label for="loginPass">Password</label>
                    <input type="password" id="loginPass" class="form-input" placeholder="Enter your password" required>
                </div>
                <button type="submit" class="submit-btn">Log In</button>
            </form>

            <!-- Sign Up Form -->
            <form class="auth-form" id="signupForm">
                <div class="form-group">
                    <label for="signupEmail">Email Address</label>
                    <input type="email" id="signupEmail" class="form-input" placeholder="Enter your email" required>
                </div>
                <div class="form-group">
                    <label for="signupPass">Password</label>
                    <input type="password" id="signupPass" class="form-input" placeholder="Create your password" required>
                </div>
                <button type="submit" class="submit-btn">Sign Up</button>
            </form>
        </div>

        <!-- Dashboard Section -->
        <div class="dashboard-container" id="dashboardSection">
            <button class="logout-btn" id="logoutBtn">
                ← Log Out
            </button>

            <div class="days-header">
                <h2>Select Your Challenge Day</h2>
            </div>

            <div class="days-grid" id="daysGrid"></div>
        </div>
    </div>

    <!-- Savings Amount Modal -->
    <div class="savings-modal" id="savingsModal">
        <div class="modal-card">
            <span class="close-modal" id="closeModal">&times;</span>
            <div class="modal-header">
                <h3>Day <span id="currentDay">1</span> Savings Target</h3>
            </div>

            <div class="mode-selector">
                <button class="mode-btn active" data-mode="normal">Normal</button>
                <button class="mode-btn" data-mode="low">Low</button>
                <button class="mode-btn" data-mode="challenge">Challenge</button>
            </div>

            <div class="savings-display">
                <div class="savings-amount" id="savingsValue">₱ 20.00</div>
            </div>
        </div>
    </div>

    <script>
        // DOM Elements
        const authSection = document.getElementById('authSection');
        const dashboardSection = document.getElementById('dashboardSection');
        const loginTab = document.getElementById('loginTab');
        const signupTab = document.getElementById('signupTab');
        const loginForm = document.getElementById('loginForm');
        const signupForm = document.getElementById('signupForm');
        const logoutBtn = document.getElementById('logoutBtn');
        const daysGrid = document.getElementById('daysGrid');
        const savingsModal = document.getElementById('savingsModal');
        const currentDay = document.getElementById('currentDay');
        const savingsValue = document.getElementById('savingsValue');
        const modeBtns = document.querySelectorAll('.mode-btn');
        const closeModal = document.getElementById('closeModal');

        // Savings Configuration (Philippine Peso)
        const CHALLENGE_DATA = {
            low: (day) => day * 5,       // Lower amounts: Day1=₱5, Day36=₱180
            normal: (day) => day * 20,   // Standard amounts: Day1=₱20, Day36=₱720
            challenge: (day) => day * 50 // Higher amounts: Day1=₱50, Day36=₱1800
        };

        let activeDay = 1;
        let activeMode = 'normal';

        // Initialize Days Grid
        function loadDaysGrid() {
            daysGrid.innerHTML = '';
            for (let i = 1; i <= 36; i++) {
                const dayButton = document.createElement('button');
                dayButton.className = `day-btn ${i === activeDay ? 'selected' : ''}`;
                dayButton.textContent = i;
                dayButton.dataset.day = i;
                dayButton.addEventListener('click', () => openSavingsModal(i));
                daysGrid.appendChild(dayButton);
            }
        }

        // Open Modal with Selected Day
        function openSavingsModal(day) {
            activeDay = day;
            currentDay.textContent = day;
            updateSavingsAmount();
            
            // Highlight selected day
            document.querySelectorAll('.day-btn').forEach(btn => {
                btn.classList.toggle('selected', btn.dataset.day == day);
            });

            savingsModal.style.display = 'flex';
        }

        // Update Savings Amount Based on Mode & Day
        function updateSavingsAmount() {
            const amount = CHALLENGE_DATA[activeMode](activeDay);
            savingsValue.textContent = `₱ ${amount.toFixed(2)}`;
        }

        // Auth Tab Switching
        loginTab.addEventListener('click', () => {
            loginTab.classList.add('active');
            signupTab.classList.remove('active');
            loginForm.classList.add('active');
            signupForm.classList.remove('active');
        });

        signupTab.addEventListener('click', () => {
            signupTab.classList.add('active');
            loginTab.classList.remove('active');
            signupForm.classList.add('active');
            loginForm.classList.remove('active');
        });

        // Mock Auth Submission
        loginForm.addEventListener('submit', (e) => {
            e.preventDefault();
            authSection.style.display = 'none';
            dashboardSection.style.display = 'block';
            loadDaysGrid();
        });

        signupForm.addEventListener('submit', (e) => {
            e.preventDefault();
            authSection.style.display = 'none';
            dashboardSection.style.display = 'block';
            loadDaysGrid();
        });

        // Logout Action
        logoutBtn.addEventListener('click', () => {
            dashboardSection.style.display = 'none';
            authSection.style.display = 'block';
            loginForm.reset();
            signupForm.reset();
        });

        // Mode Selection
        modeBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                modeBtns.forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                activeMode = btn.dataset.mode;
                updateSavingsAmount();
            });
        });

        // Close Modal
        closeModal.addEventListener('click', () => {
            savingsModal.style.display = 'none';
        });

        window.addEventListener('click', (e) => {
            if (e.target === savingsModal) savingsModal.style.display = 'none';
        });

        // Auto-open Day 1 modal on first dashboard load (optional)
        dashboardSection.addEventListener('display', () => {
            if (activeDay === 1) openSavingsModal(1);
        });
    </script>
</body>
</html>
