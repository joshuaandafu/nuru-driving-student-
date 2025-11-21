# nuru-driving-student-
<!DOCTYPE html>
<html lang="en">
<head>
    <base target="_self">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DrivePro - Student Management System</title>
    <meta name="description" content="Complete driving school management system with admin, instructor, and student dashboards">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: "#1e40af",
                        secondary: "#3b82f6",
                        accent: "#f59e0b",
                        success: "#10b981",
                        warning: "#f59e0b",
                        danger: "#ef4444"
                    },
                    spacing: {
                        "unit": "1rem"
                    }
                }
            }
        }
    </script>
</head>
<body class="min-h-screen bg-gray-50">
    <!-- Login Page -->
    <div id="loginPage" class="min-h-screen flex items-center justify-center bg-gradient-to-br from-blue-50 to-indigo-100">
        <div class="max-w-md w-full bg-white rounded-2xl shadow-xl p-8">
            <div class="text-center mb-8">
                <h1 class="text-3xl font-bold text-primary">DrivePro</h1>
                <p class="text-gray-600 mt-2">Student Management System</p>
            </div>
            
            <form id="loginForm" class="space-y-6">
                <div>
                    <label for="email" class="block text-sm font-medium text-gray-700 mb-2">Email Address</label>
                    <input 
                        type="email" 
                        id="email" 
                        class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent transition"
                        placeholder="Enter your email"
                        required
                    >
                </div>
                
                <div>
                    <label for="password" class="block text-sm font-medium text-gray-700 mb-2">Password</label>
                    <input 
                        type="password" 
                        id="password" 
                        class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent transition"
                        placeholder="Enter your password"
                        required
                    >
                </div>
                
                <div>
                    <label for="userType" class="block text-sm font-medium text-gray-700 mb-2">Login As</label>
                    <select 
                        id="userType" 
                        class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent transition"
                    >
                        <option value="student">Student</option>
                        <option value="instructor">Instructor</option>
                        <option value="admin">Administrator</option>
                    </select>
                </div>
                
                <button 
                    type="submit"
                    class="w-full bg-primary text-white py-3 px-4 rounded-lg font-semibold hover:bg-blue-700 transition duration-200"
                >
                    Sign In
                </button>
            </form>
            
            <div class="mt-6 text-center">
                <p class="text-sm text-gray-600">
                    Demo Accounts:<br>
                    Student: student@drivepro.com<br>
                    Instructor: instructor@drivepro.com<br>
                    Admin: admin@drivepro.com
                </p>
            </div>
        </div>
    </div>

    <!-- Admin Dashboard -->
    <div id="adminDashboard" class="hidden min-h-screen bg-gray-50">
        <header class="bg-white shadow-sm border-b">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex justify-between items-center py-4">
                    <div class="flex items-center">
                        <h1 class="text-2xl font-bold text-primary">DrivePro Admin</h1>
                    </div>
                    <div class="flex items-center space-x-4">
                        <span class="text-gray-700">Welcome, Admin</span>
                        <button onclick="logout()" class="text-gray-600 hover:text-primary transition">Logout</button>
                    </div>
                </div>
            </div>
        </header>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
            <!-- Stats Overview -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                <div class="bg-white rounded-lg shadow p-6">
                    <div class="flex items-center">
                        <div class="p-3 rounded-full bg-blue-100 text-primary">
                            <i class="fas fa-users text-xl"></i>
                        </div>
                        <div class="ml-4">
                            <p class="text-sm font-medium text-gray-600">Total Students</p>
                            <p class="text-2xl font-bold text-gray-900" data-stat="totalStudents">0</p>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-lg shadow p-6">
                    <div class="flex items-center">
                        <div class="p-3 rounded-full bg-green-100 text-success">
                            <i class="fas fa-chalkboard-teacher text-xl"></i>
                        </div>
                        <div class="ml-4">
                            <p class="text-sm font-medium text-gray-600">Instructors</p>
                            <p class="text-2xl font-bold text-gray-900" data-stat="totalInstructors">0</p>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-lg shadow p-6">
                    <div class="flex items-center">
                        <div class="p-3 rounded-full bg-yellow-100 text-warning">
                            <i class="fas fa-calendar-alt text-xl"></i>
                        </div>
                        <div class="ml-4">
                            <p class="text-sm font-medium text-gray-600">Today's Lessons</p>
                            <p class="text-2xl font-bold text-gray-900" data-stat="todaysLessons">0</p>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-lg shadow p-6">
                    <div class="flex items-center">
                        <div class="p-3 rounded-full bg-red-100 text-danger">
                            <i class="fas fa-exclamation-circle text-xl"></i>
                        </div>
                        <div class="ml-4">
                            <p class="text-sm font-medium text-gray-600">Pending Actions</p>
                            <p class="text-2xl font-bold text-gray-900" data-stat="pendingActions">0</p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Main Content Tabs -->
            <div class="bg-white rounded-lg shadow">
                <div class="border-b border-gray-200">
                    <nav class="flex -mb-px">
                        <button onclick="switchAdminTab('users')" class="admin-tab active py-4 px-6 border-b-2 border-primary text-primary font-medium">Users</button>
                        <button onclick="switchAdminTab('schedule')" class="admin-tab py-4 px-6 border-b-2 border-transparent text-gray-500 hover:text-gray-700 font-medium">Schedule</button>
                        <button onclick="switchAdminTab('assignments')" class="admin-tab py-4 px-6 border-b-2 border-transparent text-gray-500 hover:text-gray-700 font-medium">Assignments</button>
                        <button onclick="switchAdminTab('notifications')" class="admin-tab py-4 px-6 border-b-2 border-transparent text-gray-500 hover:text-gray-700 font-medium">Notifications</button>
                    </nav>
                </div>

                <!-- Users Management -->
                <div id="adminUsers" class="admin-content p-6">
                    <div class="flex justify-between items-center mb-6">
                        <h2 class="text-xl font-semibold text-gray-900">User Management</h2>
                        <button class="bg-primary text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition">
                            <i class="fas fa-plus mr-2"></i>Add New User
                        </button>
                    </div>
                    
                    <div class="overflow-x-auto">
                        <table class="min-w-full divide-y divide-gray-200">
                            <thead class="bg-gray-50">
                                <tr>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Name</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Email</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Role</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Status</th>
                                    <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Actions</th>
                                </tr>
                            </thead>
                            <tbody class="bg-white divide-y divide-gray-200">
                                <tr>
                                    <td class="px-6 py-4 whitespace-nowrap">
                                        <div class="flex items-center">
                                            <div class="h-10 w-10 flex-shrink-0">
                                                <img class="h-10 w-10 rounded-full" src="https://picsum.photos/40?random=1" alt="John Doe">
                                            </div>
                                            <div class="ml-4">
                                                <div class="text-sm font-medium text-gray-900">John Doe</div>
                                            </div>
                                        </div>
                                    </td>
                                    <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">john.doe@example.com</td>
                                    <td class="px-6 py-4 whitespace-nowrap">
                                        <span class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full bg-blue-100 text-blue-800">Student</span>
                                    </td>
                                    <td class="px-6 py-4 whitespace-nowrap">
                                        <span class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full bg-green-100 text-green-800">Active</span>
                                    </td>
                                    <td class="px-6 py-4 whitespace-nowrap text-sm font-medium">
                                        <button class="text-primary hover:text-blue-700 mr-3">Edit</button>
                                        <button class="text-danger hover:text-red-700">Delete</button>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Schedule Management -->
                <div id="adminSchedule" class="admin-content hidden p-6">
                    <h2 class="text-xl font-semibold text-gray-900 mb-6">Lesson Schedule</h2>
                    <!-- Schedule content would go here -->
                </div>

                <!-- Assignment Management -->
                <div id="adminAssignments" class="admin-content hidden p-6">
                    <h2 class="text-xl font-semibold text-gray-900 mb-6">Instructor Assignments</h2>
                    <!-- Assignment content would go here -->
                </div>

                <!-- Notifications Management -->
                <div id="adminNotifications" class="admin-content hidden p-6">
                    <h2 class="text-xl font-semibold text-gray-900 mb-6">Send Notifications</h2>
                    <!-- Notifications content would go here -->
                </div>
            </div>
        </div>
    </div>

    <!-- Instructor Dashboard -->
    <div id="instructorDashboard" class="hidden min-h-screen bg-gray-50">
        <header class="bg-white shadow-sm border-b">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex justify-between items-center py-4">
                    <div class="flex items-center">
                        <h1 class="text-2xl font-bold text-primary">DrivePro Instructor</h1>
                    </div>
                    <div class="flex items-center space-x-4">
                        <span class="text-gray-700">Welcome, Instructor</span>
                        <button onclick="logout()" class="text-gray-600 hover:text-primary transition">Logout</button>
                    </div>
                </div>
            </div>
        </header>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- Students List -->
                <div class="lg:col-span-2">
                    <div class="bg-white rounded-lg shadow">
                        <div class="px-6 py-4 border-b border-gray-200">
                            <h2 class="text-xl font-semibold text-gray-900">My Students</h2>
                        </div>
                        <div class="p-6">
                            <div class="space-y-4">
                                <div class="flex items-center justify-between p-4 border border-gray-200 rounded-lg">
                                    <div class="flex items-center">
                                        <img class="h-12 w-12 rounded-full" src="https://picsum.photos/48?random=2" alt="Student">
                                        <div class="ml-4">
                                            <h3 class="text-sm font-medium text-gray-900">Sarah Johnson</h3>
                                            <p class="text-sm text-gray-500">Lesson 5/10 completed</p>
                                        </div>
                                    </div>
                                    <div class="flex space-x-2">
                                        <button class="bg-primary text-white px-3 py-1 rounded text-sm hover:bg-blue-700 transition">Progress</button>
                                        <button class="bg-success text-white px-3 py-1 rounded text-sm hover:bg-green-700 transition">Attendance</button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Quick Actions -->
                <div class="space-y-6">
                    <div class="bg-white rounded-lg shadow p-6">
                        <h3 class="text-lg font-semibold text-gray-900 mb-4">Today's Schedule</h3>
                        <div class="space-y-3">
                            <div class="flex justify-between items-center p-3 bg-blue-50 rounded">
                                <div>
                                    <p class="font-medium">Sarah Johnson</p>
                                    <p class="text-sm text-gray-600">10:00 AM - 11:30 AM</p>
                                </div>
                                <span class="bg-primary text-white px-2 py-1 rounded text-xs">In Progress</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-lg shadow p-6">
                        <h3 class="text-lg font-semibold text-gray-900 mb-4">Quick Actions</h3>
                        <div class="space-y-3">
                            <button class="w-full bg-primary text-white py-2 px-4 rounded hover:bg-blue-700 transition">Update Progress</button>
                            <button class="w-full bg-success text-white py-2 px-4 rounded hover:bg-green-700 transition">Mark Attendance</button>
                            <button class="w-full bg-warning text-white py-2 px-4 rounded hover:bg-yellow-700 transition">Send Message</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Student Dashboard -->
    <div id="studentDashboard" class="hidden min-h-screen bg-gray-50">
        <header class="bg-white shadow-sm border-b">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex justify-between items-center py-4">
                    <div class="flex items-center">
                        <h1 class="text-2xl font-bold text-primary">DrivePro Student</h1>
                    </div>
                    <div class="flex items-center space-x-4">
                        <span class="text-gray-700">Welcome, Student</span>
                        <button onclick="logout()" class="text-gray-600 hover:text-primary transition">Logout</button>
                    </div>
                </div>
            </div>
        </header>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- Progress Overview -->
                <div class="lg:col-span-2">
                    <div class="bg-white rounded-lg shadow p-6">
                        <h2 class="text-xl font-semibold text-gray-900 mb-6">My Progress</h2>
                        
                        <div class="mb-6">
                            <div class="flex justify-between mb-2">
                                <span class="text-sm font-medium text-gray-700">Course Completion</span>
                                <span class="text-sm font-medium text-primary">40%</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-2">
                                <div class="bg-primary h-2 rounded-full" style="width: 40%"></div>
                            </div>
                        </div>

                        <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-6">
                            <div class="text-center p-4 bg-blue-50 rounded-lg">
                                <p class="text-2xl font-bold text-primary">4</p>
                                <p class="text-sm text-gray-600">Lessons Completed</p>
                            </div>
                            <div class="text-center p-4 bg-green-50 rounded-lg">
                                <p class="text-2xl font-bold text-success">12</p>
                                <p class="text-sm text-gray-600">Hours Driven</p>
                            </div>
                            <div class="text-center p-4 bg-yellow-50 rounded-lg">
                                <p class="text-2xl font-bold text-warning">6</p>
                                <p class="text-sm text-gray-600">Lessons Remaining</p>
                            </div>
                            <div class="text-center p-4 bg-red-50 rounded-lg">
                                <p class="text-2xl font-bold text-danger">0</p>
                                <p class="text-sm text-gray-600">Cancellations</p>
                            </div>
                        </div>
                    </div>

                    <!-- Upcoming Lessons -->
                    <div class="bg-white rounded-lg shadow mt-6">
                        <div class="px-6 py-4 border-b border-gray-200">
                            <h2 class="text-xl font-semibold text-gray-900">Upcoming Lessons</h2>
                        </div>
                        <div class="p-6">
                            <div class="space-y-4">
                                <div class="flex justify-between items-center p-4 border border-gray-200 rounded-lg">
                                    <div>
                                        <h3 class="font-medium text-gray-900">Driving Lesson #5</h3>
                                        <p class="text-sm text-gray-600">Tomorrow, 2:00 PM - 3:30 PM</p>
                                        <p class="text-sm text-gray-600">Instructor: Mike Johnson</p>
                                    </div>
                                    <div class="flex space-x-2">
                                        <button class="bg-primary text-white px-3 py-1 rounded text-sm hover:bg-blue-700 transition">Details</button>
                                        <button class="bg-danger text-white px-3 py-1 rounded text-sm hover:bg-red-700 transition">Cancel</button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Sidebar -->
                <div class="space-y-6">
                    <!-- Instructor Info -->
                    <div class="bg-white rounded-lg shadow p-6">
                        <h3 class="text-lg font-semibold text-gray-900 mb-4">My Instructor</h3>
                        <div class="flex items-center">
                            <img class="h-16 w-16 rounded-full" src="https://picsum.photos/64?random=3" alt="Instructor">
                            <div class="ml-4">
                                <h4 class="font-medium text-gray-900">Mike Johnson</h4>
                                <p class="text-sm text-gray-600">5 years experience</p>
                                <p class="text-sm text-primary">4.8/5 rating</p>
                            </div>
                        </div>
                    </div>

                    <!-- Quick Actions -->
                    <div class="bg-white rounded-lg shadow p-6">
                        <h3 class="text-lg font-semibold text-gray-900 mb-4">Quick Actions</h3>
                        <div class="space-y-3">
                            <button class="w-full bg-primary text-white py-2 px-4 rounded hover:bg-blue-700 transition">Book Lesson</button>
                            <button class="w-full bg-success text-white py-2 px-4 rounded hover:bg-green-700 transition">View Progress</button>
                            <button class="w-full bg-warning text-white py-2 px-4 rounded hover:bg-yellow-700 transition">Contact Support</button>
                        </div>
                    </div>

                    <!-- Notifications -->
                    <div class="bg-white rounded-lg shadow p-6">
                        <h3 class="text-lg font-semibold text-gray-900 mb-4">Notifications</h3>
                        <div class="space-y-2">
                            <div class="p-3 bg-blue-50 rounded">
                                <p class="text-sm font-medium">Lesson reminder</p>
                                <p class="text-xs text-gray-600">Your lesson tomorrow at 2:00 PM is confirmed</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Current user state
        let currentUser = null;
        let authToken = null;

        // API base URL
        const API_BASE = window.location.origin;

        // Initialize the application
        document.addEventListener("DOMContentLoaded", function() {
            const loginForm = document.getElementById("loginForm");
            if (loginForm) {
                loginForm.addEventListener("submit", handleLogin);
            }

            // Check if user is already logged in
            const token = localStorage.getItem('authToken');
            if (token) {
                authToken = token;
                // Validate token and show dashboard
                validateToken();
            }
        });

        // Validate stored token
        async function validateToken() {
            try {
                // For now, just decode the token locally (in production, validate with backend)
                const payload = JSON.parse(atob(authToken.split('.')[1]));
                currentUser = {
                    id: payload.id,
                    name: payload.name,
                    email: payload.email,
                    role: payload.role
                };
                showDashboard(payload.role);
                loadDashboardData();
            } catch (error) {
                console.error('Token validation failed:', error);
                localStorage.removeItem('authToken');
                authToken = null;
            }
        }

        // Handle login form submission
        async function handleLogin(event) {
            event.preventDefault();

            const email = document.getElementById("email").value;
            const password = document.getElementById("password").value;
            const userType = document.getElementById("userType").value;

            try {
                const response = await fetch(`${API_BASE}/api/login`, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({
                        email,
                        password,
                        userType
                    })
                });

                const data = await response.json();

                if (response.ok) {
                    authToken = data.token;
                    currentUser = data.user;
                    localStorage.setItem('authToken', authToken);
                    showDashboard(data.user.role);
                    loadDashboardData();
                } else {
                    alert(data.message || "Login failed. Please try again.");
                }
            } catch (error) {
                console.error('Login error:', error);
                alert("Network error. Please try again.");
            }
        }

        // Show appropriate dashboard based on user role
        function showDashboard(role) {
            // Hide all dashboards first
            document.getElementById("loginPage").classList.add("hidden");
            document.getElementById("adminDashboard").classList.add("hidden");
            document.getElementById("instructorDashboard").classList.add("hidden");
            document.getElementById("studentDashboard").classList.add("hidden");

            // Show the correct dashboard
            switch(role) {
                case "admin":
                    document.getElementById("adminDashboard").classList.remove("hidden");
                    break;
                case "instructor":
                    document.getElementById("instructorDashboard").classList.remove("hidden");
                    break;
                case "student":
                    document.getElementById("studentDashboard").classList.remove("hidden");
                    break;
            }
        }

        // Load dashboard data based on user role
        async function loadDashboardData() {
            if (!authToken) return;

            try {
                if (currentUser.role === 'admin') {
                    await loadAdminDashboard();
                } else if (currentUser.role === 'instructor') {
                    await loadInstructorDashboard();
                } else if (currentUser.role === 'student') {
                    await loadStudentDashboard();
                }
            } catch (error) {
                console.error('Error loading dashboard data:', error);
            }
        }

        // Load admin dashboard data
        async function loadAdminDashboard() {
            try {
                // Load stats
                const statsResponse = await fetch(`${API_BASE}/api/dashboard/stats`, {
                    headers: {
                        'Authorization': `Bearer ${authToken}`
                    }
                });

                if (statsResponse.ok) {
                    const stats = await statsResponse.json();
                    document.querySelector('[data-stat="totalStudents"]').textContent = stats.totalStudents;
                    document.querySelector('[data-stat="totalInstructors"]').textContent = stats.totalInstructors;
                    document.querySelector('[data-stat="todaysLessons"]').textContent = stats.todaysLessons;
                    document.querySelector('[data-stat="pendingActions"]').textContent = stats.pendingActions;
                }

                // Load users
                const usersResponse = await fetch(`${API_BASE}/api/users`, {
                    headers: {
                        'Authorization': `Bearer ${authToken}`
                    }
                });

                if (usersResponse.ok) {
                    const users = await usersResponse.json();
                    renderUsersTable(users);
                }
            } catch (error) {
                console.error('Error loading admin dashboard:', error);
            }
        }

        // Render users table for admin
        function renderUsersTable(users) {
            const tbody = document.querySelector('#adminUsers tbody');
            tbody.innerHTML = '';

            users.forEach(user => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td class="px-6 py-4 whitespace-nowrap">
                        <div class="flex items-center">
                            <div class="h-10 w-10 flex-shrink-0">
                                <img class="h-10 w-10 rounded-full" src="https://picsum.photos/40?random=${user._id}" alt="${user.name}">
                            </div>
                            <div class="ml-4">
                                <div class="text-sm font-medium text-gray-900">${user.name}</div>
                            </div>
                        </div>
                    </td>
                    <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${user.email}</td>
                    <td class="px-6 py-4 whitespace-nowrap">
                        <span class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full bg-blue-100 text-blue-800">${user.role}</span>
                    </td>
                    <td class="px-6 py-4 whitespace-nowrap">
                        <span class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full ${user.isActive ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'}">${user.isActive ? 'Active' : 'Inactive'}</span>
                    </td>
                    <td class="px-6 py-4 whitespace-nowrap text-sm font-medium">
                        <button class="text-primary hover:text-blue-700 mr-3" onclick="editUser('${user._id}')">Edit</button>
                        <button class="text-danger hover:text-red-700" onclick="deleteUser('${user._id}')">Delete</button>
                    </td>
                `;
                tbody.appendChild(row);
            });
        }

        // Load instructor dashboard data
        async function loadInstructorDashboard() {
            try {
                const response = await fetch(`${API_BASE}/api/lessons`, {
                    headers: {
                        'Authorization': `Bearer ${authToken}`
                    }
                });

                if (response.ok) {
                    const lessons = await response.json();
                    renderInstructorLessons(lessons);
                }
            } catch (error) {
                console.error('Error loading instructor dashboard:', error);
            }
        }

        // Render instructor lessons
        function renderInstructorLessons(lessons) {
            const container = document.querySelector('#instructorDashboard .space-y-4');
            container.innerHTML = '';

            lessons.forEach(lesson => {
                const lessonDiv = document.createElement('div');
                lessonDiv.className = 'flex items-center justify-between p-4 border border-gray-200 rounded-lg';
                lessonDiv.innerHTML = `
                    <div class="flex items-center">
                        <img class="h-12 w-12 rounded-full" src="https://picsum.photos/48?random=${lesson.studentId._id}" alt="${lesson.studentId.name}">
                        <div class="ml-4">
                            <h3 class="text-sm font-medium text-gray-900">${lesson.studentId.name}</h3>
                            <p class="text-sm text-gray-500">Lesson ${lesson.type.split('#')[1] || '1'}/10 completed</p>
                        </div>
                    </div>
                    <div class="flex space-x-2">
                        <button class="bg-primary text-white px-3 py-1 rounded text-sm hover:bg-blue-700 transition" onclick="updateProgress('${lesson._id}')">Progress</button>
                        <button class="bg-success text-white px-3 py-1 rounded text-sm hover:bg-green-700 transition" onclick="markAttendance('${lesson._id}')">Attendance</button>
                    </div>
                `;
                container.appendChild(lessonDiv);
            });
        }

        // Load student dashboard data
        async function loadStudentDashboard() {
            try {
                const response = await fetch(`${API_BASE}/api/lessons`, {
                    headers: {
                        'Authorization': `Bearer ${authToken}`
                    }
                });

                if (response.ok) {
                    const lessons = await response.json();
                    renderStudentLessons(lessons);
                    updateStudentStats(lessons);
                }
            } catch (error) {
                console.error('Error loading student dashboard:', error);
            }
        }

        // Render student lessons
        function renderStudentLessons(lessons) {
            const container = document.querySelector('#studentDashboard .space-y-4');
            container.innerHTML = '';

            lessons.forEach(lesson => {
                const lessonDiv = document.createElement('div');
                lessonDiv.className = 'flex justify-between items-center p-4 border border-gray-200 rounded-lg';
                lessonDiv.innerHTML = `
                    <div>
                        <h3 class="font-medium text-gray-900">${lesson.type}</h3>
                        <p class="text-sm text-gray-600">${new Date(lesson.date).toLocaleDateString()}, ${lesson.time}</p>
                        <p class="text-sm text-gray-600">Instructor: ${lesson.instructorId.name}</p>
                    </div>
                    <div class="flex space-x-2">
                        <button class="bg-primary text-white px-3 py-1 rounded text-sm hover:bg-blue-700 transition">Details</button>
                        <button class="bg-danger text-white px-3 py-1 rounded text-sm hover:bg-red-700 transition" onclick="cancelLesson('${lesson._id}')">Cancel</button>
                    </div>
                `;
                container.appendChild(lessonDiv);
            });
        }

        // Update student stats
        function updateStudentStats(lessons) {
            const completedLessons = lessons.filter(l => l.status === 'completed').length;
            const totalLessons = lessons.length;
            const completionPercentage = totalLessons > 0 ? Math.round((completedLessons / totalLessons) * 100) : 0;

            document.querySelector('[data-stat="completedLessons"]').textContent = completedLessons;
            document.querySelector('[data-stat="remainingLessons"]').textContent = Math.max(0, 10 - completedLessons);
            document.querySelector('[data-stat="completionPercentage"]').textContent = `${completionPercentage}%`;
            document.querySelector('[data-progress="completion"]').style.width = `${completionPercentage}%`;
        }

        // Logout function
        function logout() {
            currentUser = null;
            authToken = null;
            localStorage.removeItem('authToken');
            document.getElementById("adminDashboard").classList.add("hidden");
            document.getElementById("instructorDashboard").classList.add("hidden");
            document.getElementById("studentDashboard").classList.add("hidden");
            document.getElementById("loginPage").classList.remove("hidden");

            // Reset login form
            document.getElementById("loginForm").reset();
        }

        // Admin tab switching
        function switchAdminTab(tabName) {
            // Remove active class from all tabs
            document.querySelectorAll(".admin-tab").forEach(tab => {
                tab.classList.remove("active", "border-primary", "text-primary");
                tab.classList.add("border-transparent", "text-gray-500");
            });

            // Add active class to clicked tab
            event.target.classList.add("active", "border-primary", "text-primary");
            event.target.classList.remove("border-transparent", "text-gray-500");

            // Hide all content
            document.querySelectorAll(".admin-content").forEach(content => {
                content.classList.add("hidden");
            });

            // Show selected content
            document.getElementById("admin" + tabName.charAt(0).toUpperCase() + tabName.slice(1)).classList.remove("hidden");
        }

        // Placeholder functions for future implementation
        function editUser(userId) {
            console.log('Edit user:', userId);
            // TODO: Implement edit user functionality
        }

        function deleteUser(userId) {
            console.log('Delete user:', userId);
            // TODO: Implement delete user functionality
        }

        function updateProgress(lessonId) {
            console.log('Update progress for lesson:', lessonId);
            // TODO: Implement progress update
        }

        function markAttendance(lessonId) {
            console.log('Mark attendance for lesson:', lessonId);
            // TODO: Implement attendance marking
        }

        function cancelLesson(lessonId) {
            console.log('Cancel lesson:', lessonId);
            // TODO: Implement lesson cancellation
        }
    </script>
</body>
</html>
