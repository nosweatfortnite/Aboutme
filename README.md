## Aboutme

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>No Sweat | About Me</title>

    <style>
        :root {
            --bg: #0f1220;
            --card: #171a2e;
            --accent: #7c7cff;
            --text: #eaeaf0;
            --muted: #a1a1c2;
            --border: rgba(255, 255, 255, 0.08);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: radial-gradient(circle at top, #1b1f3b, var(--bg));
            color: var(--text);
            line-height: 1.7;
            padding: 40px 20px;
        }

        .container {
            max-width: 900px;
            margin: auto;
            animation: fadeIn 0.8s ease-in-out;
        }

        header {
            text-align: center;
            margin-bottom: 40px;
        }

        .profile-pic {
            width: 160px;
            height: 160px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid var(--accent);
            box-shadow: 0 0 25px rgba(124, 124, 255, 0.4);
            margin-bottom: 20px;
        }

        header h1 {
            font-size: 2.5rem;
            color: var(--accent);
            margin-bottom: 8px;
        }

        header p {
            color: var(--muted);
            font-size: 1rem;
        }

        .card {
            background: var(--card);
            border: 1px solid var(--border);
            border-radius: 14px;
            padding: 25px;
            margin-bottom: 25px;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .card:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 30px rgba(124, 124, 255, 0.15);
        }

        h2 {
            color: var(--accent);
            margin-bottom: 12px;
            font-size: 1.4rem;
        }

        ul {
            margin-left: 20px;
            margin-top: 10px;
        }

        ul li {
            margin-bottom: 8px;
            color: var(--muted);
        }

        .links a {
            display: inline-block;
            margin: 6px 10px 6px 0;
            padding: 10px 14px;
            background: rgba(124, 124, 255, 0.12);
            border: 1px solid var(--border);
            border-radius: 10px;
            color: var(--accent);
            text-decoration: none;
            font-size: 0.9rem;
            transition: background 0.2s ease, transform 0.2s ease;
        }

        .links a:hover {
            background: rgba(124, 124, 255, 0.25);
            transform: translateY(-2px);
        }

        footer {
            text-align: center;
            margin-top: 40px;
            font-size: 0.85rem;
            color: var(--muted);
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(15px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
    </style>
</head>
<body>

<div class="container">

    <header>
        <!-- Profile Image -->
        <img src="profile.png" alt="Aston Profile Picture" class="profile-pic">

        <h1>About Me</h1>
        <p>ᴀsᴛᴏɴ 💙 / Panther_Cattreats</p>
    </header>

    <div class="card">
        <h2>Who I Am</h2>
        <p>
            I’m Aston. I usually play Roblox roleplay games such as Camden Roleplay and ER:LC,
            where I primarily roleplay as MET Police or LAS.
        </p>
        <p>
            I’ve worked as a paramedic in UKBLRP and Camden, and I have experience across multiple
            ER:LC servers including LA Roleplay, ACRP, SLRPC, and UKBRUM.
        </p>
    </div>

    <div class="card">
        <h2>Roles & Experience</h2>
        <ul>
            <li>Moderation Team – UKBRUM</li>
            <li>Police Constable – UKCR</li>
            <li>Paramedic – UKBLRP & Camden</li>
            <li>Experienced Roblox & ER:LC Roleplayer</li>
        </ul>
    </div>

    <div class="card">
        <h2>Achievements & Highlights</h2>
        <ul>
            <li>Built my first successful website</li>
            <li>Learned and developed medical roleplay systems</li>
        </ul>
    </div>

    <div class="card">
        <h2>Contact & Links</h2>
        <div class="links">
            <a href="https://astonpro22.github.io/booking/" target="_blank">📅 Booking System</a>
            <a href="https://www.tiktok.com/@panther_cattreats" target="_blank">🎵 TikTok</a>
            <a href="https://www.youtube.com/@Panther_cattreats" target="_blank">▶️ YouTube</a>
            <a href="https://x.com/AstonproReal" target="_blank">🐦 Twitter / X</a>
        </div>
    </div>

    <footer>
        © 2026 Aston / Panther_Cattreats. All rights reserved.
    </footer>

</div>

</body>
</html>

