<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Bushra ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Poppins', sans-serif;
      overflow: hidden;
      position: relative;
      cursor: none; /* optional: hide default cursor for effect */
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      font-size: 20px;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      pointer-events: none;
    }

    @keyframes float {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-100vh) scale(1.5); opacity:0; }
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 0.6s ease;
      z-index: 10;
      position: relative;
    }

    h1 { color: #ff4d6d; font-size: 24px; margin-bottom: 15px; }
    p { font-size: 17px; color: #444; line-height: 1.5; }
    .buttons { position: relative; height: 90px; margin-top: 25px; }
    button {
      padding: 12px 26px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
      transition: all 0.45s ease;
    }
    .yes { background: #ff4d6d; color: white; left: 40px; }
    .no { background: #adb5bd; color: white; right: 40px; }

    @keyframes fadeIn { from { opacity:0; transform:scale(0.95); } to { opacity:1; transform:scale(1); } }

    /* Confetti */
    .confetti {
      position: absolute;
      width: 10px; height: 10px;
      opacity: 0.8; pointer-events: none;
      border-radius: 3px;
      animation: confettiFall linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity:1; }
      100% { transform: translateY(100vh) rotate(360deg); opacity:0; }
    }

    /* Heartbeat animation */
    @keyframes heartbeat { 0%,100%{transform:scale(1);}25%{transform:scale(1.2);}50%{transform:scale(0.95);}75%{transform:scale(1.1);} }
    .heartbeat { display:inline-block; animation:heartbeat 1s infinite; }
    .fade-in { opacity:0; animation:fadeInText 2s forwards; animation-delay:0.5s; }
    @keyframes fadeInText { to{opacity:1;} }

    /* Cursor-following hearts */
    .cursor-heart {
      position: absolute;
      font-size: 16px;
      pointer-events: none;
      color: #ff4d6d;
      opacity: 0.9;
      animation: floatUp 1.2s forwards;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity:1; }
      100% { transform: translateY(-50px) scale(1.2); opacity:0; }
    }
  </style>
</head>
<body>

  <!-- Background music -->
  <audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2023/03/05/audio_87a74f1e2a.mp3?filename=soft-love-piano-111342.mp3" type="audio/mpeg">
  </audio>

  <div class="card" id="card">
    <h1>Hey Bushra… 🌙</h1>
    <p>ek chhoti si baat bolni thi <br><small>(promise, awkward nahi hoga 😅)</small></p>
    <div class="buttons">
      <button class="yes" onclick="nextScreen()">Sunna hai 💫</button>
      <button class="no" onmouseover="moveNo()">Ignore 🙈</button>
    </div>
  </div>

  <script>
    /* Floating hearts */
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.fontSize = (12 + Math.random() * 24) + 'px';
      heart.style.animationDuration = (4 + Math.random() * 4) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 500);

    /* Proposal flow */
    let step = 0;
    const screens = [
      { title:"Bushra 💕", text:"Jab bhi tum mere khayalon me aate ho…<br>main thoda sa zyada smile kar deta hoon 😌<br><br>blame tumhara hai 😉" },
      { title:"Sach bolun? 😅", text:"Tum perfect nahi ho…<br>main bhi nahi hoon 😄<br><br>shayad isi liye hum interesting hain 🌷" },
      { title:"Ek chhota sa wada 🤞", text:"Main dramatic waade nahi karta…<br>par tumhare jokes pe fake laugh bhi karunga 😄❤️" },
      { title:"Bushra 🌙", text:"Agar tum bhi thoda sa feel karti ho…<br>jo main karta hoon 😌<br><br><strong>Will you be my Valentine?</strong>" }
    ];

    function nextScreen() {
      step++;
      if(step < screens.length){
        document.getElementById("card").innerHTML = `
          <h1>${screens[step].title}</h1>
          <p>${screens[step].text}</p>
          <div class="buttons">
            <button class="yes" onclick="nextScreen()">Next ➡️</button>
            <button class="no" onmouseover="moveNo()">NO 🙃</button>
          </div>`;
      } else { yesPage(); }
    }

    /* NO button – slightly slower */
    function moveNo(){
      const noBtn = document.querySelector(".no");
      const x = Math.random()*180;
      const y = Math.random()*60;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    /* YES page */
    function yesPage(){
      document.body.innerHTML = `
        <div style="
          height:100vh;
          width:100%;
          display:flex;
          flex-direction:column;
          justify-content:center;
          align-items:center;
          text-align:center;
          background:linear-gradient(135deg,#ff9a9e,#fad0c4);
          font-family:Poppins,sans-serif;">
          
          <h1 style="color:#ff4d6d;">Yaaay Bushra 💖🎉</h1>
          <p class="fade-in" style="font-size:20px;color:#333;">
            And always remember, <span class="heartbeat">I love you so much ❤️</span>
          </p>
          <p style="margin-top:20px;">Happy Valentine’s Day 🌹</p>
        </div>
      `;

      // Confetti
      for(let i=0;i<120;i++){
        const confetti = document.createElement('div');
        confetti.className='confetti';
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.backgroundColor=`hsl(${Math.random()*360},70%,60%)`;
        confetti.style.width=confetti.style.height=(5+Math.random()*10)+'px';
        confetti.style.animationDuration=(3+Math.random()*3)+'s';
        document.body.appendChild(confetti);
        setTimeout(()=>confetti.remove(),6000);
      }

      // Cursor-follow hearts
      document.addEventListener('mousemove', e=>{
        const heart = document.createElement('div');
        heart.className='cursor-heart';
        heart.innerHTML='❤️';
        heart.style.left = e.pageX + 'px';
        heart.style.top = e.pageY + 'px';
        document.body.appendChild(heart);
        setTimeout(()=>heart.remove(),1200);
      });
    }
  </script>
</body>
</html>
