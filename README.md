# Class-duties
a website used for teachers to look their duties and marks for the exam
<!DOCTYPE html>
<html>
<head>
  <title>Teacher Duty Manager</title>
  <style>
    body { font-family: sans-serif; padding: 20px; background: #f0f8ff; }
    table { width: 100%; border-collapse: collapse; margin-top: 20px; }
    th, td { border: 1px solid #ccc; padding: 10px; text-align: center; }
    button { padding: 10px 15px; margin-top: 10px; }
  </style>
</head>
<body>
  <h2>Welcome, Teachers 👩‍🏫👨‍🏫</h2>
  <p>Use this tool to manage and shuffle duty assignments.</p>

  <table id="dutyTable">
    <tr><th>Day</th><th>Duty</th><th>Assigned Teacher</th></tr>
    <tr><td>Monday</td><td>Assembly</td><td>Ms. A</td></tr>
    <tr><td>Tuesday</td><td>Lunch</td><td>Mr. B</td></tr>
    <tr><td>Wednesday</td><td>Library</td><td>Ms. C</td></tr>
  </table>

  <button onclick="shuffleDuties()">🔄 Shuffle Duties</button>

  <script>
    function shuffleDuties() {
      const teachers = ["Ms. A", "Mr. B", "Ms. C", "Mr. D", "Ms. E"];
      const rows = document.querySelectorAll("#dutyTable tr");
      for (let i = 1; i < rows.length; i++) {
        const randomTeacher = teachers[Math.floor(Math.random() * teachers.length)];
        rows[i].cells[2].innerText = randomTeacher;
      }
    }
  </script>
</body>
</html>
