<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Boeing 737 Familiarización — Workbook Interactivo</title>
  <style>
    :root {
      --bg: #0b1220;
      --card: #131d33;
      --card-2: #192642;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --ok: #22c55e;
      --ok-bg: rgba(34, 197, 94, 0.16);
      --bad: #ef4444;
      --bad-bg: rgba(239, 68, 68, 0.16);
      --border: rgba(148, 163, 184, 0.18);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      padding: 20px;
    }
    .app {
      max-width: 780px;
      margin: 0 auto;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 20px 50px rgba(0,0,0,0.45);
    }
    .progress-wrap {
      height: 6px;
      background: rgba(255,255,255,0.08);
    }
    .progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--accent), #22c55e);
      transition: width 0.25s ease;
    }
    .auto-bar-wrap {
      height: 4px;
      background: transparent;
    }
    .auto-bar {
      height: 100%;
      width: 0%;
      background: var(--accent);
      transition: width linear;
    }
    header {
      padding: 18px 22px;
      border-bottom: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      justify-content: space-between;
      align-items: center;
    }
    h1 { font-size: 1.15rem; margin: 0; }
    .sub { color: var(--muted); font-size: 0.85rem; margin-top: 2px; }
    .stats {
      display: flex;
      gap: 10px;
      font-size: 0.85rem;
      font-weight: 600;
    }
    .pill {
      background: var(--card-2);
      border: 1px solid var(--border);
      padding: 6px 10px;
      border-radius: 999px;
    }
    main { padding: 22px; }
    .q-meta {
      color: var(--accent);
      font-size: 0.85rem;
      font-weight: 700;
      margin-bottom: 8px;
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }
    .q-text {
      font-size: 1.15rem;
      line-height: 1.45;
      margin-bottom: 18px;
      font-weight: 600;
    }
    .options { display: grid; gap: 10px; }
    .opt {
      width: 100%;
      text-align: left;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 16px;
      font-size: 0.98rem;
      line-height: 1.4;
      cursor: pointer;
      transition: transform 0.08s ease, border-color 0.15s ease, background 0.15s ease;
    }
    .opt:hover:not(:disabled) {
      border-color: var(--accent);
      transform: translateY(-1px);
    }
    .opt:disabled { cursor: default; }
    .opt.correct {
      background: var(--ok-bg);
      border-color: var(--ok);
      color: #dcfce7;
    }
    .opt.wrong {
      background: var(--bad-bg);
      border-color: var(--bad);
      color: #fee2e2;
    }
    .footer-bar {
      margin-top: 18px;
      padding-top: 14px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: space-between;
      align-items: center;
      font-size: 0.85rem;
      color: var(--muted);
    }
    select, button.btn {
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 8px 12px;
      font-size: 0.88rem;
      cursor: pointer;
    }
    button.btn.primary {
      background: var(--accent);
      color: #061322;
      font-weight: 700;
      border: none;
    }
    .result-box { text-align: center; padding: 12px 0; }
    .score-big { font-size: 2.5rem; font-weight: 800; margin: 8px 0; }
    .pass { color: var(--ok); }
    .fail { color: var(--bad); }
    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
      margin-top: 18px;
    }
    .review-list {
      margin-top: 22px;
      text-align: left;
      display: grid;
      gap: 10px;
      max-height: 360px;
      overflow-y: auto;
    }
    .review-item {
      background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px;
      font-size: 0.88rem;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="progress-wrap"><div class="progress-bar" id="progressBar"></div></div>
    <div class="auto-bar-wrap"><div class="auto-bar" id="autoBar"></div></div>
    <header>
      <div>
        <h1>Boeing 737 Familiarización — Workbook</h1>
        <div class="sub">Nota mínima: 80% · Avance automático · Reintentos ilimitados</div>
      </div>
      <div class="stats">
        <span class="pill" id="qCounter">1 / 60</span>
        <span class="pill" id="scorePill">0%</span>
      </div>
    </header>
    <main id="stage"></main>
  </div>

  <script>
    const RAW_QUESTIONS = [
      { q: "1) What is the First Officer's instrument panel?", a: "P3 panel", d: ["P1 panel", "P5 overhead panel"] },
      { q: "2) Which main circuit breaker panels are behind the First Officer and Captain?", a: "P6 and P18", d: ["P1 and P2", "P28 and P37"] },
      { q: "2b) Which are the three main jack points on the aircraft?", a: "Wing jacking points A and B and aft body jacking point C", d: ["Nose jacking point A and two main gear jacking points B and C", "Forward fuselage station 130 and both wing tips"] },
      { q: "3) Where is located the external power panel?", a: "On the right side of the fuselage near the nose", d: ["On the left side of the fuselage near the aft cargo door", "Inside the main wheel well"] },
      { q: "4) What is the purpose of the Nitrogen Generation System?", a: "Removes oxygen in the center tank air to a level which does not support combustion", d: ["Pressurizes the potable water tank", "Supplies inert gas to inflate emergency slides"] },
      { q: "5) What is the purpose of the engine Fuel Spar Valve Battery?", a: "Makes sure that the engine fuel feed system always has power to close the engine fuel spar valve", d: ["Provides backup power to the EEC during engine start", "Powers the fuel quantity totalizer on the ground"] },
      { q: "6) What is the purpose of Water Scavenge Ejector Pumps?", a: "Removes water from the low points of each tank to prevent corrosion", d: ["Transfers fuel from the center tank to the main tanks", "Scavenges oil from the accessory gearbox"] },
      { q: "7) The primary flight control system has these components:", a: "Aileron (2), Elevator (2), and Rudder", d: ["Flight spoilers, leading edge slats, and trailing edge flaps", "Ailerons, horizontal stabilizer, and flight spoilers"] },
      { q: "8) The nose wheel steering system supplies:", a: "Ground directional control of the airplane", d: ["Automatic braking during rejected takeoff", "Nose gear extension and retraction"] },
      { q: "9) Which are the zones that the Air Conditioning system controls the temperature?", a: "The flight compartment and the passenger cabin", d: ["The flight compartment and the cargo compartments", "The passenger cabin and the avionics bay"] },
      { q: "10) How many thermocouples are on the APU exhaust section?", a: "Two chromel/alumel", d: ["Four platinum resistance sensors", "One single EGT probe"] },
      { q: "11) When does the Electronic Engine Control (EEC) operate automatically the engine ignition systems during operation?", a: "When it sees a possible engine flameout condition", d: ["Whenever the landing gear is extended", "Continuously during cruise flight"] },
      { q: "12) The ignition exciters change the 115V AC input to:", a: "DC voltage of approximately 15,000 to 20,000V for spark igniter", d: ["28V DC regulated power for the EEC", "400 Hz constant-frequency AC power"] },
      { q: "13) There are 12 Variable Bleed Valves (VBV) that bypass Low Pressure Compressor discharge air. This airflow prevents:", a: "LPC stall during deceleration", d: ["High Pressure Turbine overtemperature", "Cabin overpressurization"] },
      { q: "14) What is the purpose of the thrust reverser (T/R) system?", a: "Changes the direction of the fan air exhaust to help create reverse thrust", d: ["Reduces core exhaust velocity during climb", "Locks the fan rotor when shut down"] },
      { q: "15) The engine oil system supplies oil to:", a: "Lubricate, cool, and clean the engine bearings and gears", d: ["Actuate the thrust reverser translating sleeves", "Cool the cabin air conditioning packs"] },
      { q: "16) AOA sensor, TAT probe, and Pitot probes are heated by:", a: "Electrical power", d: ["Engine bleed air", "Hydraulic pressure"] },
      { q: "17) What is the purpose of the airplane exterior lights?", a: "Supply light for airplane identification, direction, and to aid in the safe operation of the airplane", d: ["Illuminate only the cargo compartments during loading", "Provide emergency lighting inside the passenger cabin"] },
      { q: "18) The water heating system supplies hot water to:", a: "The lavatory hot water faucet", d: ["The forward and aft galleys only", "The potable water holding tank"] },
      { q: "19) Where are the two master caution lights and two system master caution annunciators located?", a: "P7 glareshield", d: ["P5 overhead panel", "P3 instrument panel"] },
      { q: "20) When does the doors warning system give a visual indication?", a: "The door is not secure or not latched", d: ["Whenever the cabin is pressurized above 1 psi", "Only when the parking brake is set"] },
      { q: "21) What is the purpose of the oxygen system?", a: "To provide oxygen for the crew and passengers when required", d: ["To pressurize the hydraulic reservoirs", "To purge fuel tanks before maintenance"] },
      { q: "22) During a start or motor procedure, the engine starting system uses pneumatic power to turn:", a: "Engine's N2 rotor", d: ["Engine's N1 fan independently of the core", "APU load compressor"] },
      { q: "23) What is the purpose of flight spoilers?", a: "Assist the ailerons for roll control", d: ["Extend the leading edge of the wing", "Increase lift during takeoff"] },
      { q: "24) The pitot static system provides:", a: "Measure pitot and static air pressure", d: ["Cabin altitude and differential pressure", "Engine oil and fuel pressures"] },
      { q: "25) How many VHF communications antennas does the B737-600/700/800/900 have?", a: "3", d: ["2", "4"] },
      { q: "26) The engine fuel flow indicator is displayed at:", a: "P2 panel", d: ["P6 circuit breaker panel", "P18 circuit breaker panel"] },
      { q: "27) The autopilot mode is a function of:", a: "Digital Flight Control System (DFCS)", d: ["Air Conditioning Pack Controller", "Fuel Quantity Indication System"] },
      { q: "28) When you move the steering wheel full travel, how many maximum degrees can the nose wheels turn?", a: "78 degrees", d: ["45 degrees", "90 degrees"] },
      { q: "29) Which system provides water tank pressurization?", a: "The pneumatic system or the air compressor", d: ["The hydraulic System A", "The electrical battery bus"] },
      { q: "30) What are the advantages of composite materials?", a: "Corrosion resistant, increased fatigue life, and lightweight", d: ["Higher density and lower cost than steel", "Require frequent repainting against corrosion"] },
      { q: "31) How many EECs are installed in each engine?", a: "There is one EEC and it has two computers on each engine", d: ["Two separate EEC units per engine", "One EEC shared between both engines"] },
      { q: "32) What zone is the Upper Half of Fuselage?", a: "Zone 200", d: ["Zone 100", "Zone 500"] },
      { q: "33) The main fuel storage area is divided into:", a: "Three integral fuel tanks", d: ["Two bladder tanks in the fuselage", "Four external wing pod tanks"] },
      { q: "34) How are the hydraulic systems identified?", a: "System A, System B, and Standby", d: ["Green, Blue, and Yellow", "Left, Center, and Right"] },
      { q: "35) What does the Power Transfer Unit (PTU) system provide?", a: "An alternate power source for autoslat operation if System B EDP pressure is lost", d: ["Pressurization for the Standby hydraulic system", "Emergency electrical power from the RAT"] },
      { q: "36) What is the function of the main gear torsion link?", a: "Prevent rotation between shock strut inner and outer cylinders without affecting reciprocating action during normal operation", d: ["Retract the main landing gear into the wheel well", "Lock the landing gear in the down position"] },
      { q: "37) How many thermocouples does the APU have for EGT indications?", a: "2", d: ["4", "6"] },
      { q: "38) What does the APU EGT indicating system perform?", a: "Measures the temperature of the APU engine exhaust", d: ["Controls APU fuel shutoff valve position", "Regulates APU bleed air pressure"] },
      { q: "39) Where is bleed air obtained from engines 1 & 2?", a: "From 5th and 9th stages of the compressor", d: ["From 1st and 3rd stages of the fan", "From the High Pressure Turbine exhaust"] },
      { q: "40) Where is the main cabin pressurization outflow valve located?", a: "Right of the airplane centerline", d: ["Left of the airplane centerline on the nose", "In the forward cargo compartment"] },
      { q: "41) The Boeing 737-600/700/800/900 is powered by which two turbofan engines?", a: "CFM56-7B", d: ["IAE V2500", "Pratt & Whitney PW1100G"] },
      { q: "42) Which two sources control the High Pressure Turbine (HPT) clearance control system?", a: "9th stage bleed air and 4th stage bleed air", d: ["Ram air and engine oil", "System A and System B hydraulics"] },
      { q: "43) The green WINDOW HEAT ON light illuminates to indicate:", a: "The window heat controller is applying heat to the associated window", d: ["Window overheat condition has occurred", "The window heater circuit is turned off"] },
      { q: "44) What is the name of the plane perpendicular to the fuselage centerline measured from a point 130 inches forward of the nose?", a: "Body Fuselage Station", d: ["Water Line", "Buttock Line"] },
      { q: "45) What is the function of Transformer Rectifier (T-R) units?", a: "Converting 115V AC to 28V DC power", d: ["Converting 28V DC to 115V AC power", "Stepping down 28V DC to 5V DC"] },
      { q: "46) Where is the APU remote control panel located?", a: "P28 panel", d: ["P7 glareshield", "P3 instrument panel"] },
      { q: "47) What is the function of the Static Inverter?", a: "Converts 28V DC to 115V AC", d: ["Converts 115V AC to 28V DC", "Regulates generator frequency"] },
      { q: "48) What do fire and overheat detection systems provide?", a: "Aural and visual alert", d: ["Automatic fire bottle discharge only", "Engine shutdown without warning"] },
      { q: "49) The water system supplies potable water to:", a: "The galley and lavatories", d: ["The engine cooling system", "The wheel well fire loop"] },
      { q: "50) What are measuring fuel sticks used for?", a: "Used to determine fuel quantity", d: ["Used to drain water from the fuel tanks", "Used to check fuel pressure"] },
      { q: "51) How many minutes of communications and conversations can the Voice Recorder System (CVR) record?", a: "The latest 120 minutes", d: ["The latest 30 minutes", "The latest 25 hours"] },
      { q: "52) What detects incorrect system conditions and flight crew alerts?", a: "The aural warning module", d: ["The potable water controller", "The static inverter"] },
      { q: "53) The Flight Data Recorder System (FDRS) stores airplane parameters and system data for:", a: "The last 25 hours of operations", d: ["The last 120 minutes", "The last 100 flight cycles"] },
      { q: "54) Where is the potable water tank located?", a: "Aft of the AFT cargo compartment", d: ["Forward of the forward cargo compartment", "In the upper fuselage crown"] },
      { q: "55) What is the purpose of the Common Display System (CDS)?", a: "Supply navigation and engine information to the flight crew", d: ["Control cabin temperature zones", "Manage fuel tank crossfeed valves"] },
      { q: "56) What is the purpose of the Flight Data Recorder System (FDRS)?", a: "Gets and stores airplane parameters from airplane systems and sensors", d: ["Records cockpit voice communications", "Displays flight plan routing"] },
      { q: "57) Where are the overwing emergency exit doors located?", a: "Above the wings", d: ["At the forward entry doors", "In the aft tailcone"] },
      { q: "58) [PDF] Where is located the water quantity indicator?", a: "At the attendant panel", d: ["On the P7 glareshield", "On the P28 panel"] },
      { q: "59) [PDF] Where is located the waste quantity indicator?", a: "At the attendant panel", d: ["On the P3 instrument panel", "On the P6 circuit breaker panel"] }
    ];

    let pool = [];
    let index = 0;
    let correctCount = 0;
    let answered = [];
    let delayMs = 1300;
    let timer = null;

    const stage = document.getElementById("stage");
    const qCounter = document.getElementById("qCounter");
    const scorePill = document.getElementById("scorePill");
    const progressBar = document.getElementById("progressBar");
    const autoBar = document.getElementById("autoBar");

    function shuffle(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function startQuiz(customList = RAW_QUESTIONS) {
      clearTimeout(timer);
      autoBar.style.transition = "none";
      autoBar.style.width = "0%";
      pool = shuffle(customList).map(item => ({
        q: item.q,
        correct: item.a,
        choices: shuffle([item.a, ...item.d])
      }));
      index = 0;
      correctCount = 0;
      answered = [];
      renderQuestion();
    }

    function updateHeader() {
      const total = pool.length;
      const done = answered.length;
      const pct = done === 0 ? 0 : Math.round((correctCount / total) * 100);
      qCounter.textContent = `${Math.min(index + 1, total)} / ${total}`;
      scorePill.textContent = `${pct}% (${correctCount}/${total})`;
      progressBar.style.width = `${(done / total) * 100}%`;
    }

    function renderQuestion() {
      updateHeader();
      const item = pool[index];
      stage.innerHTML = `
        <div class="q-meta">Pregunta ${index + 1} de ${pool.length}</div>
        <div class="q-text">${item.q}</div>
        <div class="options">
          ${item.choices.map((c, i) => `
            <button class="opt" data-val="${encodeURIComponent(c)}">
              <strong>${["A", "B", "C"][i]}.</strong> ${c}
            </button>
          `).join("")}
        </div>
        <div class="footer-bar">
          <label>
            Avance automático:
            <select id="speedSelect">
              <option value="900" ${delayMs === 900 ? "selected" : ""}>Rápido (0.9s)</option>
              <option value="1300" ${delayMs === 1300 ? "selected" : ""}>Normal (1.3s)</option>
              <option value="2000" ${delayMs === 2000 ? "selected" : ""}>Lento (2.0s)</option>
            </select>
          </label>
          <button class="btn" id="restartBtn">Reiniciar</button>
        </div>
      `;

      document.getElementById("speedSelect").addEventListener("change", (e) => {
        delayMs = Number(e.target.value);
      });
      document.getElementById("restartBtn").addEventListener("click", () => startQuiz());

      stage.querySelectorAll(".opt").forEach(btn => {
        btn.addEventListener("click", () => handleAnswer(btn, decodeURIComponent(btn.dataset.val)));
      });
    }

    function handleAnswer(clickedBtn, chosen) {
      const item = pool[index];
      const isRight = chosen === item.correct;
      if (isRight) correctCount++;

      answered.push({ q: item.q, chosen, correct: item.correct, isRight });
      updateHeader();

      stage.querySelectorAll(".opt").forEach(btn => {
        btn.disabled = true;
        const val = decodeURIComponent(btn.dataset.val);
        if (val === item.correct) btn.classList.add("correct");
        if (btn === clickedBtn && !isRight) btn.classList.add("wrong");
      });

      autoBar.style.transition = "none";
      autoBar.style.width = "0%";
      requestAnimationFrame(() => {
        requestAnimationFrame(() => {
          autoBar.style.transition = `width ${delayMs}ms linear`;
          autoBar.style.width = "100%";
        });
      });

      timer = setTimeout(() => {
        index++;
        if (index < pool.length) {
          renderQuestion();
        } else {
          renderResults();
        }
      }, delayMs);
    }

    function renderResults() {
      progressBar.style.width = "100%";
      const total = pool.length;
      const pct = Math.round((correctCount / total) * 100);
      const passed = pct >= 80;
      const mistakes = answered.filter(x => !x.isRight).map(x => {
        const orig = RAW_QUESTIONS.find(r => r.q === x.q);
        return orig;
      }).filter(Boolean);

      stage.innerHTML = `
        <div class="result-box">
          <div class="q-meta">Resultado Final</div>
          <div class="score-big ${passed ? "pass" : "fail"}">${pct}%</div>
          <div>Aciertos: <strong>${correctCount}</strong> de <strong>${total}</strong> (Mínimo requerido: 80%)</div>
          <p style="color: var(--muted); margin-top: 8px;">
            ${passed ? "¡Aprobaste el cuestionario!" : "Aún no alcanzas el 80%. ¡Inténtalo de nuevo!"}
          </p>
          <div class="actions">
            <button class="btn primary" id="retryAll">Reintentar todo</button>
            ${mistakes.length > 0 ? `<button class="btn" id="retryMistakes">Repasar errores (${mistakes.length})</button>` : ""}
          </div>
          <div class="review-list">
            ${answered.map((x, idx) => `
              <div class="review-item" style="border-color: ${x.isRight ? "rgba(34,197,94,0.4)" : "rgba(239,68,68,0.4)"}">
                <div><strong>${idx + 1}.</strong> ${x.q}</div>
                <div style="margin-top:6px; color:#86efac;">Correcta: ${x.correct}</div>
                ${!x.isRight ? `<div style="color:#fca5a5;">Tu respuesta: ${x.chosen}</div>` : ""}
              </div>
            `).join("")}
          </div>
        </div>
      `;

      document.getElementById("retryAll").addEventListener("click", () => startQuiz());
      const errBtn = document.getElementById("retryMistakes");
      if (errBtn) {
        errBtn.addEventListener("click", () => startQuiz(mistakes));
      }
    }

    startQuiz();
  </script>
</body>
</html>
