<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>PePee 💖</title>  
    <style>  
        :root {  
            --primary-pink: #ff7aa5;  
            --soft-pink: #ffe6ee;  
            --dark-pink: #d63c6b;  
        }  
  
        body {  
            margin: 0;  
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;  
            background: linear-gradient(var(--soft-pink), #ffd1e3);  
            text-align: center;  
            overflow-x: hidden;  
            color: #333;  
        }  
  
        /* Initial Envelope Screen */  
        #envelope {  
            position: fixed;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 100vh;  
            display: flex;  
            flex-direction: column;  
            justify-content: center;  
            align-items: center;  
            font-size: 1.5rem;  
            background: #ffd8e6;  
            cursor: pointer;  
            z-index: 10;  
            transition: opacity 0.8s ease;  
        }  
  
        #envelope span {  
            font-size: 4rem;  
            display: block;  
            margin-bottom: 20px;  
            animation: bounce 2s infinite;  
        }  
  
        @keyframes bounce {  
            0%, 20%, 50%, 80%, 100% {transform: translateY(0);}  
            40% {transform: translateY(-20px);}  
            60% {transform: translateY(-10px);}  
        }  
  
        /* Main Card Container */  
        .paper {  
            display: none; /* Hidden until opened */  
            opacity: 0;  
            max-width: 600px;  
            margin: 20px auto;  
            background: white;  
            padding: 25px;  
            border-radius: 30px;  
            box-shadow: 0 15px 35px rgba(255, 120, 160, 0.3);  
            width: 90%; /* Responsive width */  
            box-sizing: border-box;  
            transition: opacity 1.5s ease;  
        }  
  
        h1 {  
            font-size: 2.5rem;  
            color: var(--dark-pink);  
            margin-bottom: 10px;  
        }  
  
        .letter-content {  
            font-size: 1.1rem;  
            line-height: 1.7;  
            text-align: left;  
            margin-top: 20px;  
            white-space: pre-line; /* Keeps your formatting */  
        }  
  
        /* Responsive Gallery Grid */  
        .gallery {  
            display: grid;  
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));  
            gap: 12px;  
            margin-top: 30px;  
        }  
  
        .gallery img {  
            width: 100%;  
            height: 180px;  
            object-fit: cover;  
            border-radius: 15px;  
            box-shadow: 0 5px 15px rgba(255, 182, 193, 0.6);  
            transition: transform 0.3s ease;  
        }  
  
        .gallery img:hover {  
            transform: scale(1.05);  
        }  
  
        /* Floating Petals */  
        .petal {  
            position: fixed;  
            top: -20px;  
            font-size: 20px;  
            user-select: none;  
            pointer-events: none;  
            z-index: 1;  
            animation: fall linear infinite;  
        }  
  
        @keyframes fall {  
            0% { transform: translateY(-10vh) rotate(0deg); }  
            100% { transform: translateY(110vh) rotate(360deg); }  
        }  
  
        button {  
            padding: 15px 40px;  
            font-size: 1.1rem;  
            border: none;  
            background: var(--primary-pink);  
            color: white;  
            border-radius: 50px;  
            cursor: pointer;  
            margin-top: 30px;  
            box-shadow: 0 4px 15px rgba(255, 122, 165, 0.4);  
        }  
  
        button:active {  
            transform: scale(0.95);  
        }  
  
    </style>  
</head>  
<body>  
  
<div id="envelope">  
    <span>💌</span>  
    Tap to open PePee's letter  
</div>  
  
<audio id="bgMusic" loop>  
    <source src="https://cdn.pixabay.com/audio/2022/03/15/audio_4d7f0f0e45.mp3" type="audio/mpeg">  
</audio>  
  
<div class="paper">  
    <h1>PePee 💖</h1>  
      
    <div class="letter-content">  
        PePee…    
  
        နောင့်လေပီပီးကိုသဘောကျတယ် အရမ်းကိုသဘောကျတယ်  
        ပီပီးအသံလေးတွေသဘောကျတယ်  
        စကားပြောပုံလေးတွေကိုသဘောကျတယ်  
        ပီပီးအပြုံးတွေကိုသဘောကျတယ်  
        အဲ့တော့ ကိုကို သိလိုက်တာ   
        ပီပီးရဲ့ physical ကိုသဘောကျတာထက် ပီပီးရဲ့ mental ကိုသဘောကျတာ အဲ့တော့ ကိုက ပီပီးရဲ့ဖြစ်တည်မှုတိုင်းကိုသဘောကျနေမိတာပါ  
          
        ပီပီးကိုအရမ်းလည်းစိတ်ပူတယ် အရာရာကွာ   
        ပီပီးဘာလုပ်နေမလဲ အဆင်မပြေရဲ့လား  
        နေမကောင်းရဲ့လား တခုခုစားပီးပီလား  
        ရေချိုးပီးခြမ်းနေမလား ခေါင်းလျော်ပီးဆံပင်တွေကိုခြောက်အောင်သုတ်ပါ့မလား အရာရာတွေးပီးစိတ်ပူတယ်  
        ဘာကြောင့်ရယ်တော့မသိဘူး ပီပီးကိုချစ်လို့ပဲထင်ပါရဲ့ ပီပီးကိုစိတ်ပူတဲ့စိတ်ကိုထိန်းလို့မရဘူး  
        တခါတလေ ကိုကိုလေ သိမ်ငယ်စိတ်ဖြစ်တယ် ကိုယ်ကပီပီးဘေးကလူတွေနဲ့ယှဉ်နိုင်ပါ့မလား…..  
        တွေးရင်း တကယ်ရင်မောတယ်  
          
        ပြန်တွေးကြည့်ရင်လည်း အပိုင်ဆိုင်သေးပေမဲ့ မဆုံးရှုံးချင်ဘူး နောင့်ဘာလို့ဒီစိတ်ကို မေ့လို့မရလည်းဆိုတာလည်းမသိဘူး ပီပီး နောင့်လည်းပြည့်စုံတဲ့သူမဟုတ်ဘူး တေဋ်နေတတ်နေတာလည်းရှိဘူး ဒီအတိုင်းပီပီးဘေးမှာ အမြဲရှိနေပေးပီး ပီပီး အပြုံးတွေကိုထိုင်ငေးချင်တဲ့ သာမာန်လူလေးတစ်ယောက်ပါ  
          
        And i love u so…..  
          
        Love is someone who sees the harsh side of you and still chooses to love you. Someone who holds you and calms you down. It’s someone who makes sure you are okay every single day.  
          
        And that someone, for me… is you.  
          
        It’s you, PePee. 💗  
    </div>  
  
    <h2>📸 Our Memories</h2>  
    <div class="gallery">  
        <img src="https://images.unsplash.com/photo-1518199266791-5375a83190b7" alt="Memory">  
        <img src="https://images.unsplash.com/photo-1511988617509-a57c8a288659" alt="Memory">  
        <img src="https://images.unsplash.com/photo-1529333166437-7750a6dd5a70" alt="Memory">  
        <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee" alt="Memory">  
    </div>  
  
    <button onclick="alert('Sending you a warm hug 🤍')">💗 Hug</button>  
</div>  
  
<script>  
    // Password Logic  
    let pass = prompt("Enter 17022026 secret password 💖");  
    if(pass !== "17022026") {  
        document.body.innerHTML = "<h2 style='margin-top:40vh;'>Access denied 💔</h2>";  
    }  
  
    // Opening Mechanism  
    document.getElementById("envelope").onclick = function() {  
        const music = document.getElementById("bgMusic");  
        const paper = document.querySelector(".paper");  
          
        // Start music on click (browsers block autoplay usually)  
        music.play().catch(e => console.log("Audio autoplay blocked"));  
          
        this.style.opacity = "0";  
        setTimeout(() => {  
            this.style.display = "none";  
            paper.style.display = "block";  
            setTimeout(() => { paper.style.opacity = "1"; }, 50);  
        }, 800);  
    }  
  
    // Floating Petals Creation  
    const colors = ["🌸", "💖", "✨", "🌷"];  
    for(let i=0; i<30; i++) {  
        let petal = document.createElement("div");  
        petal.className = "petal";  
        petal.innerHTML = colors[Math.floor(Math.random() * colors.length)];  
        petal.style.left = Math.random() * 100 + "vw";  
        petal.style.animationDuration = (Math.random() * 5 + 5) + "s";  
        petal.style.opacity = Math.random();  
        petal.style.fontSize = (Math.random() * 10 + 15) + "px";  
        document.body.appendChild(petal);  
    }  
</script>  
  
</body>  
</html>  
