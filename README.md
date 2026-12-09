<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Event Website</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background: #f5f7fb;
      color: #222;
    }

    header {
      background: #111827;
      color: white;
      padding: 20px 40px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 20px;
    }

    .hero {
      background: linear-gradient(135deg, #4f46e5, #7c3aed);
      color: white;
      text-align: center;
      padding: 100px 20px;
    }

    .hero h1 {
      font-size: 48px;
      margin-bottom: 15px;
    }

    .hero p {
      margin-bottom: 25px;
    }

    .button {
      background: #facc15;
      color: #111827;
      padding: 12px 24px;
      border-radius: 6px;
      text-decoration: none;
      font-weight: bold;
    }

    section {
      max-width: 1100px;
      margin: auto;
      padding: 60px 20px;
    }

    .events {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      border-radius: 10px;
      padding: 24px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    }

    .card h3 {
      margin-bottom: 10px;
      color: #4f46e5;
    }

    footer {
      background: #111827;
      color: white;
      text-align: center;
      padding: 25px;
    }
  </style>
</head>
<body>
  <header>
    <h2>EventHub</h2>
    <nav>
      <a href="#events">Events</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <div class="hero">
      <h1>Discover Amazing Events</h1>
      <p>Find conferences, concerts, workshops, and meetups near you.</p>
      <a class="button" href="#events">Explore Events</a>
    </div>

    <section id="events">
      <h2>Upcoming Events</h2>
      <br />

      <div class="events">
        <article class="card">
          <h3>Tech Conference 2026</h3>
          <p><strong>Date:</strong> January 20, 2026</p>
          <p><strong>Location:</strong> Mumbai</p>
        </*

