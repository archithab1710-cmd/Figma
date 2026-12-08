<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Event Registration</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #667eea, #764ba2);
            min-height: 100vh;
            padding: 30px 15px;
        }

        .container {
            max-width: 650px;
            margin: auto;
            background: white;
            padding: 35px;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
        }

        .header {
            text-align: center;
            margin-bottom: 25px;
        }

        .header h1 {
            color: #5b4bc4;
            margin-bottom: 10px;
        }

        .header p {
            color: #666;
            line-height: 1.5;
        }

        .event-details {
            background: #f1efff;
            padding: 18px;
            border-radius: 10px;
            margin-bottom: 25px;
            line-height: 2;
        }

        h2 {
            color: #5b4bc4;
            margin-bottom: 18px;
        }

        label {
            display: block;
            margin-bottom: 7px;
            font-weight: bold;
            color: #333;
        }

        input, select {
            width: 100%;
            padding: 12px;
            margin-bottom: 18px;
            border: 1px solid #ccc;
            border-radius: 7px;
            font-size: 15px;
        }

        input:focus, select:focus {
            outline: none;
            border-color: #764ba2;
        }

        button {
            width: 100%;
            padding: 14px;
            background: #6654d9;
            color: white;
            border: none;
            border-radius: 7px;
            font-size: 17px;
            cursor: pointer;
        }

        button:hover {
            background: #4d3ab5;
        }

        #message {
            text-align: center;
            margin-top: 20px;
            color: green;
            font-weight: bold;
        }

        .footer {
            text-align: center;
            margin-top: 25px;
            color: #777;
            font-size: 13px;
        }
    </style>
</head>

<body>

    <div class="container">

        <div class="header">
            <h1>🎉 TechFest 2026</h1>
            <p>Join us for an exciting day of technology,
            innovation and creativity!</p>
        </div>

        <div class="event-details">
            <p><b>📅 Date:</b> 20 December 2026</p>
            <p><b>📍 Venue:</b> College Auditorium</p>
            <p><b>⏰ Time:</b> 10:00 AM onwards</p>
        </div>

        <h2>Event Registration Form</h2>

        <form id="registrationForm">

            <label>Full Name</label>
            <input type="text" id="name"
                   placeholder="Enter your name" required>

            <label>Email Address</label>
            <input type="email" id="email"
                   placeholder="Enter your email" required>

            <label>Phone Number</label>
            <input type="tel" id="phone"
                   placeholder="Enter your phone number"
                   pattern="[0-9]{10}" required>

            <label>College Name</label>
            <input type="text" id="college"
                   placeholder="Enter your college name" required>

            <label>Select Event</label>
            <select id="event" required>
                <option value="">Choose an event</option>
                <option>Web Design</option>
                <option>Paper Presentation</option>
                <option>Quiz Competition</option>
                <option>Debugging</option>
                <option>Project Expo</option>
            </select>

            <button type="submit">Register Now</button>

        </form>

        <div id="message"></div>

        <div class="footer">
            © 2026 TechFest | All Rights Reserved
        </div>

    </div>

    <script>
        document.getElementById("registrationForm")
        .addEventListener("submit", function(event) {

            event.preventDefault();

            let name = document.getElementById("name").value;
            let eventName = document.getElementById("event").value;

            document.getElementById("message").innerHTML =
                "Registration Successful! 🎉<br>" +
                "Thank you, " + name +
                "! You registered for " + eventName + ".";

            document.getElementById("registrationForm").reset();

        });
    </script>

</body>
</html>
<img width="1357" height="901" alt="Screenshot (31)" src="https://github.com/user-attachments/assets/6a295029-440f-45cb-a750-57e19b5eaf9c" />
