# special-message
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Special Message</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: linear-gradient(135deg, #ffdde1, #ee9ca7);
      font-family: 'Courier New', Courier, monospace;
      overflow: hidden;
    }
    .message {
      font-size: 1.5rem;
      color: #fff;
      text-align: center;
      white-space: pre-wrap;
    }
    .hearts {
      font-size: 2rem;
      margin-bottom: 20px;
      animation: pulse 1s infinite;
    }
    @keyframes pulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.2); }
      100% { transform: scale(1); }
    }
    .hidden { display: none; }
  </style>
</head>
<body>
  <div class="container">
    <div class="hearts">💖✨🌸💫🌹</div>
    <div id="text" class="message"></div>
    <div id="signature" class="message hidden">From: Yusuf 💌</div>
  </div>

  <script>
    const text = "Hey Afeefah, you're amazing!";
    const textElement = document.getElementById("text");
    const signature = document.getElementById("signature");
    let i = 0;

    function typeWriter() {
      if (i < text.length) {
        textElement.innerHTML += text.charAt(i);
        i++;
        setTimeout(typeWriter, 100);
      } else {
        setTimeout(() => {
          signature.classList.remove("hidden");
        }, 1000);
      }
    }

    setTimeout(typeWriter, 2000);
  </script>
</body>
</html>
