# player
<!DOCTYPE html>
<html>
<body style="font-family:sans-serif;max-width:900px;margin:40px auto">
  <input id="url" placeholder="Paste YouTube link" style="width:70%;padding:8px">
  <button onclick="play()" style="padding:8px">Watch</button>
  <div id="player" style="margin-top:20px"></div>
  <script>
    function play() {
      const u = document.getElementById('url').value;
      const m = u.match(/(?:v=|youtu\.be\/|shorts\/)([\w-]{11})/);
      if (!m) return alert('Not a valid YouTube link');
      document.getElementById('player').innerHTML =
        `<iframe width="100%" height="500" allowfullscreen
          src="https://www.youtube-nocookie.com/embed/${m[1]}?rel=0"></iframe>`;
    }
  </script>
</body>
</html>
