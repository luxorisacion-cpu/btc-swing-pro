<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Análisis de Tendencia EMAs Fib - BPS</title>
    <style>
        :root { 
            --bg: #0f171e; 
            --panel: #1b2838; 
            --text: #c7d5e0; 
            --green: #00e676; 
            --red: #ff1744; 
            --yellow: #ffc107; 
            --blue: #448aff; 
        }
        body { 
            font-family: 'Inter', -apple-system, sans-serif; 
            background-color: var(--bg); 
            color: var(--text); 
            margin: 0; 
            padding: 20px; 
            font-size: 14px; 
        }
        .container { max-width: 960px; margin: auto; }
        h1 { text-align: center; color: var(--blue); margin-bottom: 5px; }
        .subtitle { text-align: center; color: #8899a6; margin-bottom: 25px; font-size: 13px; }
        .controls { display: flex; gap: 10px; justify-content: center; margin-bottom: 20px; flex-wrap: wrap; }
        select, button { padding: 10px 15px; border-radius: 6px; border: 1px solid #2a3f50; background: var(--panel); color: var(--text); font-size: 14px; cursor: pointer; transition: 0.2s; }
        button { background: var(--blue); color: #fff; font-weight: 600; border: none; }
        button:hover { background: #2962ff; }
        button:disabled { background: #455a64; cursor: not-allowed; }
        
        .dashboard { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin-bottom: 25px; }
        .card { background: var(--panel); padding: 20px; border-radius: 8px; border: 1px solid #263238; box-shadow: 0 4px 6px rgba(0,0,0,0.3); }
        .card h3 { margin: 0 0 10px 0; color: #8899a6; font-size: 12px; text-transform: uppercase; letter-spacing: 0.5px; }
        .card .value { font-size: 26px; font-weight: 700; letter-spacing: -0.5px; }
        
        .trend-alta { color: var(--green); }
        .trend-baja { color: var(--red); }
        .trend-lateral { color: var(--yellow); }
        
        .ema-table { width: 100%; border-collapse: collapse; background: var(--panel); border-radius: 8px; overflow: hidden; border: 1px solid #263238; }
        .ema-table th, .ema-table td { padding: 12px 15px; text-align: right; border-bottom: 1px solid #263238; }
        .ema-table th { background: #1a2533; color: #8899a6; font-size: 11px; text-transform: uppercase; letter-spacing: 0.5px; text-align: right; }
        .ema-table th:first-child, .ema-table td:first-child { text-align: left; }
        .ema-table tr:hover { background: #243447; }
        .positive { color: var(--green); }
        .negative { color: var(--red); }
        
        #status { text-align: center; margin: 15px 0; font-weight: 600; min-height: 20px; }
        .loading { color: var(--blue); }
        .error { color: var(--red); font-size: 13px; line-height: 1.5; }
    </style>
</head>
<body>

<div class="container">
    <h1>Análisis de Tendencia BPS</h1>
    <div class="subtitle">EMAs de Fibonacci (1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144)</div>
    
    <div class="controls">
        <select id="symbol">
            <option value="BTCUSDT">BTC/USDT</option>
            <option value="ETHUSDT">ETH/USDT</option>
            <option value="SOLUSDT">SOL/USDT</option>
            <option value="BNBUSDT">BNB/USDT</option>
        </select>
        <select id="timeframe">
            <option value="1m">1 Min</option>
            <option value="5m">5 Min</option>
            <option value="15m">15 Min</option>
            <option value="1h" selected>1 Hora</option>
            <option value="4h">4 Horas</option>
            <option value="1d">1 Día</option>
        </select>
        <button id="btn-analyze" onclick="fetchBinanceData()">Analizar Mercado</button>
    </div>

    <div id="status">Listo para analizar.</div>

    <div class="dashboard">
        <div class="card">
            <h3>Precio Actual</h3>
            <div class="value" id="price">--</div>
        </div>
        <div class="card">
            <h3>Estado de Tendencia</h3>
            <div class="value" id="trend-state">--</div>
        </div>
        <div class="card">
            <h3>Fuerza (BPS Promedio)</h3>
            <div class="value" id="strength">--</div>
        </div>
        <div class="card">
            <h3>Señales / Rupturas</h3>
            <div class="value" id="breakouts" style="font-size: 14px;">--</div>
        </div>
    </div>

    <table class="ema-table">
        <thead>
            <tr>
                <th>Periodo EMA</th>
                <th>Valor</th>
                <th>Distancia vs Anterior (BPS)</th>
                <th>Posición vs EMA 21</th>
            </tr>
        </thead>
        <tbody id="ema-body"></tbody>
    </table>
</div>

<script>
    const EMA_PERIODS = [1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144];
    const BINANCE_API = "https://api.binance.com/api/v3/klines";
    
    function calculateSingleEMA(closes, period) {
        if (closes.length === 0) return 0;
        if (closes.length < period) return closes[closes.length - 1];

        const k = 2 / (period + 1);
        let sum = 0;
        for (let i = 0; i < period; i++) {
            sum += closes[i];
        }
        let ema = sum / period;
        
        for (let i = period; i < closes.length; i++) {
            ema = (closes[i] * k) + (ema * (1 - k));
        }
        return ema;
    }

    function calculateAllEMAs(closes) {
        const emas = {};
        EMA_PERIODS.forEach(period => {
            emas[period] = calculateSingleEMA(closes, period);
        });
        return emas;
    }

    function analyzeData(closes) {
        const currentPrice = closes[closes.length - 1];
        const currentEmas = calculateAllEMAs(closes);
        const prevEmas = calculateAllEMAs(closes.slice(0, -1));

        document.getElementById('price').innerText = "$" + currentPrice.toLocaleString('en-US', {minimumFractionDigits: 2, maximumFractionDigits: 2});

        let totalBps = 0;
        let alignmentScore = 0;
        let isPerfectAlta = true;
        let isPerfectBaja = true;
        let bpsDetails = [];

        for (let i = 0; i < EMA_PERIODS.length - 1; i++) {
            const p1 = EMA_PERIODS[i];
            const p2 = EMA_PERIODS[i + 1];
            const ema1 = currentEmas[p1];
            const ema2 = currentEmas[p2];

            const bps = ((ema1 - ema2) / ema2) * 10000;
            totalBps += Math.abs(bps);
            alignmentScore += bps;

            if (ema1 < ema2) isPerfectAlta = false;
            if (ema1 > ema2) isPerfectBaja = false;

            bpsDetails.push({ period: p2, value: ema2, bps: bps });
        }
        bpsDetails.unshift({ period: EMA_PERIODS[0], value: currentEmas[EMA_PERIODS[0]], bps: 0 });

        const avgBps = totalBps / (EMA_PERIODS.length - 1);
        let trendState = "";
        let trendClass = "";

        if (avgBps < 15) {
            trendState = "LATERALIZACIÓN";
            trendClass = "trend-lateral";
        } else if (isPerfectAlta) {
            trendState = "FUERTE ALZA";
            trendClass = "trend-alta";
        } else if (isPerfectBaja) {
            trendState = "FUERTE BAJA";
            trendClass = "trend-baja";
        } else if (alignmentScore > 0) {
            trendState = "ALZA (Desordenada)";
            trendClass = "trend-alta";
        } else {
            trendState = "BAJA (Desordenada)";
            trendClass = "trend-baja";
        }

        document.getElementById('trend-state').innerText = trendState;
        document.getElementById('trend-state').className = `value ${trendClass}`;
        
        document.getElementById('strength').innerText = avgBps.toFixed(2) + " bps";
        document.getElementById('strength').className = `value ${avgBps > 15 ? (alignmentScore > 0 ? 'trend-alta' : 'trend-baja') : 'trend-lateral'}`;

        let breakouts = [];
        for(let i = 0; i < 3; i++) {
            for(let j = EMA_PERIODS.length - 2; j < EMA_PERIODS.length; j++) {
                const fastP = EMA_PERIODS[i];
                const slowP = EMA_PERIODS[j];
                
                const prevDiff = prevEmas[fastP] - prevEmas[slowP];
                const currDiff = currentEmas[fastP] - currentEmas[slowP];

                if (prevDiff < 0 && currDiff > 0) breakouts.push(`Cruce Alcista EMA${fastP}/EMA${slowP}`);
                if (prevDiff > 0 && currDiff < 0) breakouts.push(`Cruce Bajista EMA${fastP}/EMA${slowP}`);
            }
        }
        
        const breakoutEl = document.getElementById('breakouts');
        if (breakouts.length > 0) {
            breakoutEl.innerText = breakouts.join(" | ");
            breakoutEl.className = `value ${breakouts[0].includes("Alcista") ? 'trend-alta' : 'trend-baja'}`;
        } else {
            breakoutEl.innerText = "Sin rupturas recientes";
            breakoutEl.className = "value";
        }

        const tbody = document.getElementById('ema-body');
        tbody.innerHTML = "";
        bpsDetails.forEach((detail, index) => {
            const tr = document.createElement('tr');
            const bpsClass = detail.bps > 0 ? 'positive' : (detail.bps < 0 ? 'negative' : '');
            const bpsText = index === 0 ? "--" : (detail.bps > 0 ? "+" : "") + detail.bps.toFixed(2);
            let posText = index === 0 ? "--" : (detail.value > currentEmas[21] ? "Por encima" : "Por debajo");

            tr.innerHTML = `
                <td><strong>EMA ${detail.period}</strong></td>
                <td>${detail.value.toFixed(2)}</td>
                <td class="${bpsClass}">${bpsText}</td>
                <td style="font-size: 12px; color: #aaa;">${posText}</td>
            `;
            tbody.appendChild(tr);
        });
    }

    async function fetchBinanceData() {
        const btn = document.getElementById('btn-analyze');
        const statusEl = document.getElementById('status');
        const symbol = document.getElementById('symbol').value;
        const timeframe = document.getElementById('timeframe').value;
        
        btn.disabled = true;
        statusEl.className = "loading";
        statusEl.innerText = `Conectando a Binance (${symbol} / ${timeframe})...`;

        const url = `${BINANCE_API}?symbol=${symbol}&interval=${timeframe}&limit=500`;
        const controller = new AbortController();
        const timeoutId = setTimeout(() => controller.abort(), 8000);

        try {
            const response = await fetch(url, { signal: controller.signal });
            clearTimeout(timeoutId);
            
            if (!response.ok) throw new Error(`Error del servidor: ${response.status}`);
            
            const data = await response.json();
            if (data.code) throw new Error(data.msg || "Error en Binance");

            const closes = data.map(candle => parseFloat(candle[4]));
            
            statusEl.innerText = "Procesando tendencias...";
            statusEl.className = "loading";
            
            requestAnimationFrame(() => {
                setTimeout(() => {
                    analyzeData(closes);
                    statusEl.innerText = "Análisis completado con éxito.";
                    statusEl.className = "";
                    btn.disabled = false;
                }, 16);
            });

        } catch (error) {
            clearTimeout(timeoutId);
            btn.disabled = false;
            statusEl.className = "error";
            
            if (error.name === 'AbortError') {
                statusEl.innerHTML = "⚠️ Tiempo de espera agotado.";
            } else if (error.message.includes('Failed to fetch') || error.message.includes('NetworkError')) {
                statusEl.innerHTML = "🚫 Error de Red (CORS).";
            } else {
                statusEl.innerHTML = `⚠️ Ocurrió un error: ${error.message}`;
            }
        }
    }
</script>
</body>
</html>
