<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Event Flyer</title>

<style>
    *{
        margin:0;
        padding:0;
        box-sizing:border-box;
        font-family: Arial, sans-serif;
    }

    body{
        display:flex;
        justify-content:center;
        align-items:center;
        min-height:100vh;
        background:#f4f4f4;
    }

    .flyer{
        width:400px;
        background:linear-gradient(135deg,#4f46e5,#9333ea);
        color:white;
        padding:30px;
        border-radius:15px;
        text-align:center;
        box-shadow:0 10px 25px rgba(0,0,0,0.2);
    }

    .flyer h1{
        font-size:38px;
        margin-bottom:10px;
    }

    .flyer h2{
        font-size:22px;
        margin-bottom:20px;
    }

    .flyer p{
        margin:10px 0;
        font-size:16px;
    }

    .btn{
        display:inline-block;
        margin-top:20px;
        padding:12px 25px;
        background:white;
        color:#4f46e5;
        text-decoration:none;
        border-radius:30px;
        font-weight:bold;
    }
</style>
</head>
<body>

<div class="flyer">
    <h1>TECH FEST 2026</h1>
    <h2>Join the Future of Innovation</h2>

    <p>📅 Date: 15 July 2026</p>
    <p>📍 Location: Your College Campus</p>
    <p>🎤 Workshops, Competitions & Networking</p>

    <a href="#" class="btn">Register Now</a>
</div>

</body>
</html>
