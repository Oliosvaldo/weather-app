<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>WeatherApp</title>
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --bg: #0b0f1a;
      --surface: #111827;
      --card: #1a2235;
      --border: rgba(255,255,255,0.07);
      --accent: #4fd1c5;
      --accent2: #6ee7b7;
      --text: #f0f4ff;
      --muted: #8896b0;
      --danger: #f87171;
    }
    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 2rem 1rem;
      background-image:
        radial-gradient(ellipse at 20% 20%, rgba(79,209,197,0.07) 0%, transparent 60%),
        radial-gradient(ellipse at 80% 80%, rgba(110,231,183,0.05) 0%, transparent 60%);
    }
    h1 {
      font-family: 'Syne', sans-serif;
      font-size: 1.8rem;
      font-weight: 800;
      letter-spacing: -0.5px;
      margin-bottom: 0.2rem;
      background: linear-gradient(135deg, var(--accent), var(--accent2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .subtitle { font-size: 0.85rem; color: var(--muted); margin-bottom: 2rem; text-align: center; }
    .search-box { display: flex; gap: 0.5rem; width: 100%; max-width: 480px; margin-bottom: 1.5rem; }
    .search-box input {
      flex: 1;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 0.85rem 1.2rem;
      color: var(--text);
      font-family: 'DM Sans', sans-serif;
      font-size: 0.95rem;
      outline: none;
      transition: border-color 0.2s;
    }
    .search-box input::placeholder { color: var(--muted); }
    .search-box input:focus { border-color: var(--accent); }
    .search-box button {
      background: linear-gradient(135deg, var(--accent), var(--accent2));
      border: none;
      border-radius: 12px;
      padding: 0.85rem 1.4rem;
      color: #0b0f1a;
      font-family: 'Syne', sans-serif;
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
      transition: opacity 0.2s, transform 0.1s;
    }
    .search-box button:hover { opacity: 0.9; }
    .search-box button:active { transform: scale(0.97); }
    .error { color: var(--danger); font-size: 0.85rem; margin-bottom: 1rem; display: none; }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 24px;
      width: 100%;
      max-width: 480px;
      padding: 2rem;
      display: none;
      animation: fadeUp 0.4s ease;
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(16px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    .card-top { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 1.5rem; }
    .city-name { font-family: 'Syne', sans-serif; font-size: 1.5rem; font-weight: 700; }
    .country { font-size: 0.8rem; color: var(--muted); margin-top: 2px; }
    .weather-icon { font-size: 3.5rem; line-height: 1; }
    .temp {
      font-family: 'Syne', sans-serif;
      font-size: 4.5rem;
      font-weight: 800;
      line-height: 1;
      background: linear-gradient(135deg, var(--accent), var(--accent2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 0.3rem;
    }
    .description { color: var(--muted); font-size: 1rem; text-transform: capitalize; margin-bottom: 1.8rem; }
    .divider { height: 1px; background: var(--border); margin-bottom: 1.5rem; }
    .details { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; }
    .detail-item { background: var(--surface); border-radius: 14px; padding: 1rem 0.8rem; text-align: center; }
    .detail-icon { font-size: 1.4rem; margin-bottom: 0.3rem; }
    .detail-value { font-family: 'Syne', sans-serif; font-size: 1.1rem; font-weight: 700; color: var(--accent); }
    .detail-label { font-size: 0.72rem; color: var(--muted); margin-top: 2px; }
    .loading { color: var(--muted); font-size: 0.9rem; display: none; margin-bottom: 1rem; }
    footer { margin-top: 2.5rem; font-size: 0.75rem; color: var(--muted); text-align: center; }
    footer span { color: var(--accent); }
  </style>
</head>
<body>

  <h1>WeatherApp 🌤</h1>
  <p class="subtitle">Consulte o clima de qualquer cidade do mundo</p>

  <div class="search-box">
    <input type="text" id="cityInput" placeholder="Digite o nome da cidade..." />
    <button onclick="buscarClima()">Buscar</button>
  </div>

  <p class="error" id="error">❌ Cidade não encontrada. Tente novamente.</p>
  <p class="loading" id="loading">Buscando dados...</p>

  <div class="card" id="card">
    <div class="card-top">
      <div>
        <div class="city-name" id="cityName">—</div>
        <div class="country" id="country">—</div>
      </div>
      <div class="weather-icon" id="weatherIcon">🌡️</div>
    </div>
    <div class="temp" id="temp">—°C</div>
    <div class="description" id="desc">—</div>
    <div class="divider"></div>
    <div class="details">
      <div class="detail-item">
        <div class="detail-icon">💧</div>
        <div class="detail-value" id="humidity">—</div>
        <div class="detail-label">Umidade</div>
      </div>
      <div class="detail-item">
        <div class="detail-icon">💨</div>
        <div class="detail-value" id="wind">—</div>
        <div class="detail-label">Vento</div>
      </div>
      <div class="detail-item">
        <div class="detail-icon">👁️</div>
        <div class="detail-value" id="visibility">—</div>
        <div class="detail-label">Visibilidade</div>
      </div>
    </div>
  </div>

  <footer>Feito por <span>Oliosvaldo Almeida</span> · API: OpenWeatherMap</footer>

  <script>
    const API_KEY = '2ba2734e81df1b71e214d3d559bbdcb9';
    const weatherIcons = {
      Thunderstorm: '⛈️', Drizzle: '🌦️', Rain: '🌧️',
      Snow: '❄️', Clear: '☀️', Clouds: '☁️', default: '🌡️'
    };
    document.getElementById('cityInput').addEventListener('keydown', e => {
      if (e.key === 'Enter') buscarClima();
    });
    async function buscarClima() {
      const city = document.getElementById('cityInput').value.trim();
      if (!city) return;
      document.getElementById('error').style.display = 'none';
      document.getElementById('card').style.display = 'none';
      document.getElementById('loading').style.display = 'block';
      try {
        const res = await fetch(
          `https://api.openweathermap.org/data/2.5/weather?q=${encodeURIComponent(city)}&appid=${API_KEY}&units=metric&lang=pt_br`
        );
        if (!res.ok) throw new Error('Cidade não encontrada');
        const data = await res.json();
        document.getElementById('cityName').textContent = data.name;
        document.getElementById('country').textContent = data.sys.country;
        document.getElementById('temp').textContent = `${Math.round(data.main.temp)}°C`;
        document.getElementById('desc').textContent = data.weather[0].description;
        document.getElementById('humidity').textContent = `${data.main.humidity}%`;
        document.getElementById('wind').textContent = `${Math.round(data.wind.speed)} m/s`;
        document.getElementById('visibility').textContent = `${(data.visibility / 1000).toFixed(1)} km`;
        const main = data.weather[0].main;
        document.getElementById('weatherIcon').textContent = weatherIcons[main] || weatherIcons.default;
        document.getElementById('card').style.display = 'block';
      } catch (e) {
        document.getElementById('error').style.display = 'block';
      } finally {
        document.getElementById('loading').style.display = 'none';
      }
    }
  </script>

</body>
</html>
