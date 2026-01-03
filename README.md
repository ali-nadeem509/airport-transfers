# airport-transfers
Airport Transfers provides reliable and affordable airport taxi services with 24/7 availability, professional drivers, and easy online booking.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Airport Transfers | Taxi Service</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <meta name="description" content="Airport Transfers provides reliable airport taxi services with online booking, professional drivers, and 24/7 availability.">

  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #0f0f0f;
      color: #ffffff;
    }

    header {
      background: #000;
      padding: 25px;
      text-align: center;
      border-bottom: 2px solid #ffd700;
    }

    header h1 {
      margin: 0;
      color: #ffd700;
      font-size: 36px;
    }

    section {
      padding: 40px 20px;
      max-width: 1100px;
      margin: auto;
    }

    .hero {
      text-align: center;
    }

    .hero p {
      color: #ccc;
      font-size: 18px;
    }

    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-top: 30px;
    }

    .card {
      background: #1a1a1a;
      padding: 20px;
      border-radius: 10px;
      border: 1px solid #333;
    }

    .card h3 {
      color: #ffd700;
    }

    .booking {
      background: #000;
      border-top: 2px solid #ffd700;
      border-bottom: 2px solid #ffd700;
    }

    form {
      max-width: 500px;
      margin: auto;
      display: grid;
      gap: 15px;
    }

    input, select {
      padding: 12px;
      font-size: 16px;
      border-radius: 5px;
      border: none;
    }

    button {
      padding: 14px;
      background: #ffd700;
      color: #000;
      font-size: 18px;
      font-weight: bold;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    footer {
      text-align: center;
      padding: 15px;
      background: #0a0a0a;
      color: #888;
      font-size: 14px;
    }
  </style>
</head>
<body>

<header>
  <h1>Airport Transfers</h1>
  <p>Fast • Reliable • 24/7 Taxi Service</p>
</header>

<section class="hero">
  <h2>Your Trusted Airport Taxi</h2>
  <p>Professional airport pickups and drop-offs with online booking.</p>
</section>

<section>
  <div class="features">
    <div class="card">
      <h3>🚖 24/7 Availability</h3>
      <p>Day or night, we are always ready.</p>
    </div>
    <div class="card">
      <h3>✈️ Airport Specialists</h3>
      <p>On-time pickups for all flights.</p>
    </div>
    <div class="card">
      <h3>🧑‍✈️ Professional Drivers</h3>
      <p>Licensed, safe, and friendly drivers.</p>
    </div>
  </div>
</section>

<section class="booking">
  <h2 style="text-align:center;color:#ffd700;">Online Booking</h2>

  <form action="mailto:your@email.com" method="post" enctype="text/plain">
    <input type="text" name="Name" placeholder="Full Name" required>
    <input type="tel" name="Phone" placeholder="Phone Number" required>
    <input type="email" name="Email" placeholder="Email Address" required>

    <select name="Transfer Type" required>
      <option value="">Select Transfer Type</option>
      <option>Airport Pickup</option>
      <option>Airport Drop-off</option>
    </select>

    <input type="text" name="Pickup Location" placeholder="Pickup Location" required>
    <input type="text" name="Destination" placeholder="Destination" required>
    <input type="date" name="Date" required>
    <input type="time" name="Time" required>

    <button type="submit">Book Now</button>
  </form>
</section>

<footer>
  © 2025 Airport Transfers. All rights reserved.
</footer>

</body>
</html>
