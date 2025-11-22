[index.html](https://github.com/user-attachments/files/23687331/index.html)
<!DOCTYPE html>
<html lang="en">

<head>[style.css](https://github.com/user-attachments/files/23687334/style.css)body {
  font-family: Arial;![Clinic](https://github.com/user-attachments/assets/b2b84661-2bc5-4207-b627-1705de6d246e)

  background: #f5f7fa;
  margin: 0;
  padding: 0;
  text-align: center;
}

header {
  background: #1e90ff;
  padding: 20px;
  color: white;
  font-size: 28px;
}

section {
  margin-top: 30px;
}

.card {
  background: white;
  width: 300px;
  padding: 20px;
  margin: auto;
  border-radius: 10px;
  box-shadow: 0 0 10px #ccc;
}

    <meta charset="UTF-8">[about.html](https://github.com/user-attachments/files/23687333/about.html)<!DOCTYPE html>
<html>
<head>
    <title>About - Dr. Suraj Clinic</title>
    <style>
        body { font-family: Arial; margin: 0; background: #f6f6f6; }
        header { background: #0066cc; color: white; padding: 20px; text-align: center; }
        nav { background: white; padding: 10px; text-align: center; }
        nav a { margin: 0 15px; text-decoration: none; color: #0066cc; font-size: 18px; }
        .container { padding: 30px; }
    </style>
</head>
<body>

<header>
    <h1>About Our Clinic</h1>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="contact.html">Contact</a>
</nav>

<div class="container">
    <h2>Dr. Suraj</h2>
    <p>Experienced, caring and dedicated doctor providing the best healthcare.</p>
    
    <h3>Services</h3>
    <ul>
        <li>General Consultation</li>
        <li>Vaccinations</li>
        <li>Minor Procedures</li>
    </ul>
</div>

</body>
</html>

    <title>Dr. Suraj Clinic</title>
    <link rel="stylesheet" href="style.css">
    <script src="script.js"></script>
</head>

<body>

    <header>
        Welcome to Dr. Suraj's Clinic
    </header>

    <section>
        <img src="clinic.jpg" width="200">

        <div class="card">
            <h2>Clinic Timing</h2>
            <p>Mon–Sat: 9 AM – 2 PM & 5 PM – 9 PM</p>
        </div>

        <div class="card" style="margin-top: 30px;">
            <h2>Book Appointment</h2>
<div class="card" style="margin-top: 30px;">
    <h2>Find Our Clinic</h2>
    <p>Tap below to open in Google Maps</p>

    <a href="https://maps.app.goo.gl/TBiyywM4LnKiCpmv9" target="_blank" 
       style="
            display: inline-block;
            margin-top: 10px;
            background: #28a745;
            color: white;
            padding: 10px 20px;
            text-decoration: none;
            border-radius: 5px;
       ">
        📍 Open in Google Maps
    </a>
</div>


            <form onsubmit="sendToWhatsApp(); return false;">

                <input id="pname" type="text" placeholder="Full Name" required style="width: 90%; padding: 10px; margin: 5px;"><br>

                <input id="age" type="number" placeholder="Age" required style="width: 90%; padding: 10px; margin: 5px;"><br>

                <input id="problem" type="text" placeholder="Problem (e.g., Fever, Cough)" required style="width: 90%; padding: 10px; margin: 5px;"><br>

                <input id="date" type="date" required style="width: 90%; padding: 10px; margin: 5px;"><br>

                <input id="phone" type="tel" placeholder="Phone No." required style="width: 90%; padding: 10px; margin: 5px;"><br>

                <button style="
                    background: #1e90ff;
                    color: white;
                    padding: 10px 20px;
                    border: none;
                    border-radius: 5px;
                    margin-top: 10px;
                    cursor: pointer;
                ">
                    Submit
                </button>
            </form>
        </div>

    </section>
<footer style="
    background: #1e90ff;
    color: white;
    padding: 15px;
    text-align: center;
    margin-top: 40px;
">
    © 2025 Dr. Suraj Clinic | All Rights Reserved<br>
    Contact: 7043468518
</footer>

</body>

</html>
