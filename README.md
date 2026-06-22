<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Compass</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#0f172a;
    color:white;
}

header{
    position:fixed;
    top:0;
    width:100%;
    background:#111827;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:15px;
    z-index:100;
}

.logo{
    font-size:24px;
    font-weight:bold;
    color:#38bdf8;
}

.search{
    width:40%;
    padding:8px;
    border:none;
    border-radius:20px;
}

main{
    margin-top:70px;
    padding-bottom:80px;
}

.video-feed{
    display:flex;
    flex-direction:column;
    gap:20px;
    padding:15px;
}

.video-card{
    background:#1e293b;
    border-radius:15px;
    overflow:hidden;
}

.video-card video{
    width:100%;
    height:auto;
}

.video-info{
    padding:15px;
}

.actions{
    display:flex;
    gap:20px;
    margin-top:10px;
}

.bottom-nav{
    position:fixed;
    bottom:0;
    width:100%;
    background:#111827;
    display:flex;
    justify-content:space-around;
    padding:12px;
}

.bottom-nav a{
    color:white;
    text-decoration:none;
    font-size:20px;
}

.calc-btn{
    position:fixed;
    right:20px;
    bottom:90px;
    width:60px;
    height:60px;
    border-radius:50%;
    border:none;
    background:#38bdf8;
    font-size:24px;
    cursor:pointer;
}

@media(min-width:768px){
    .video-feed{
        max-width:700px;
        margin:auto;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">🧭 Compass</div>
    <input class="search" placeholder="Search">
</header>

<main>

<div class="video-feed">

<div class="video-card">
    <video controls>
        <source src="sample.mp4" type="video/mp4">
    </video>

    <div class="video-info">
        <h3>@creator</h3>
        <p>Welcome to Compass!</p>

        <div class="actions">
            <span>❤️ Like</span>
            <span>💬 Comment</span>
            <span>↗ Share</span>
        </div>
    </div>
</div>

</div>

</main>

<button class="calc-btn">🧮</button>

<nav class="bottom-nav">
    <a href="#">🏠</a>
    <a href="#">🔍</a>
    <a href="#">➕</a>
    <a href="#">🎮</a>
    <a href="#">👤</a>
</nav>

</body>
</html>
