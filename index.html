import { useState, useEffect, useRef, useCallback } from "react";

const TRACKS = {
  city: {
    name: "🏙️ Kota Metropolitan",
    bg: "linear-gradient(180deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%)",
    road: "#2d2d2d",
    roadLine: "#f0c040",
    obstacles: ["🏢", "🚦", "🗺️", "🚧"],
    ambience: "#f0c040",
    trees: ["🏢", "🏬", "🏦", "🏨"],
    surface: "aspal kota",
    grip: 0.95,
    particleColor: "#f0c040",
    skyColor: "#1a1a2e",
    groundColor: "#2a2a2a"
  },
  forest: {
    name: "🌲 Hutan Liar",
    bg: "linear-gradient(180deg, #1a3a1a 0%, #2d5a2d 50%, #1a4a1a 100%)",
    road: "#5c4a1e",
    roadLine: "#d4a017",
    obstacles: ["🌲", "🦌", "🌿", "🪨"],
    ambience: "#7fff00",
    trees: ["🌲", "🌳", "🌴", "🎋"],
    surface: "tanah hutan",
    grip: 0.7,
    particleColor: "#8B4513",
    skyColor: "#1a3a1a",
    groundColor: "#3d2b1f"
  },
  china: {
    name: "🏮 Lapangan China",
    bg: "linear-gradient(180deg, #8b0000 0%, #cc0000 30%, #ff4500 60%, #8b0000 100%)",
    road: "#8b6914",
    roadLine: "#ffd700",
    obstacles: ["🏮", "🐉", "🎋", "⛩️"],
    ambience: "#ffd700",
    trees: ["🏮", "🎋", "⛩️", "🏯"],
    surface: "jalur naga",
    grip: 0.85,
    particleColor: "#ffd700",
    skyColor: "#8b0000",
    groundColor: "#5c3a00"
  },
  japan: {
    name: "🗾 Lapangan Japan",
    bg: "linear-gradient(180deg, #ff6b9d 0%, #c9a0dc 30%, #ffd1dc 60%, #ff8fb1 100%)",
    road: "#4a4a4a",
    roadLine: "#ff69b4",
    obstacles: ["🌸", "⛩️", "🗻", "🎌"],
    ambience: "#ff69b4",
    trees: ["🌸", "⛩️", "🎌", "🏯"],
    surface: "sakura circuit",
    grip: 0.9,
    particleColor: "#ff69b4",
    skyColor: "#ff6b9d",
    groundColor: "#3a3a3a"
  }
};

const CAR_BODIES = [
  { id: "sport", name: "Sport GT", emoji: "🏎️", speed: 9, handling: 8, desc: "Cepat & lincah" },
  { id: "muscle", name: "Muscle Car", emoji: "🚗", speed: 8, handling: 6, desc: "Kuat & bertenaga" },
  { id: "suv", name: "Rally SUV", emoji: "🚙", speed: 7, handling: 9, desc: "Stabil di semua medan" },
  { id: "truck", name: "Monster Truck", emoji: "🛻", speed: 6, handling: 7, desc: "Tak terkalahkan" }
];

const ENGINE_UPGRADES = [
  { id: "stock", name: "Stock", bonus: 1, price: 0, color: "#888" },
  { id: "turbo", name: "Turbo", bonus: 1.2, price: 500, color: "#4CAF50" },
  { id: "supercharge", name: "Supercharged", bonus: 1.5, price: 1200, color: "#2196F3" },
  { id: "nitro", name: "Nitro Boost", bonus: 2.0, price: 2500, color: "#FF5722" }
];

const TIRE_UPGRADES = [
  { id: "stock", name: "Stock", grip: 0, price: 0, color: "#888" },
  { id: "sport", name: "Sport", grip: 0.1, price: 400, color: "#4CAF50" },
  { id: "racing", name: "Racing Slick", grip: 0.2, price: 1000, color: "#2196F3" },
  { id: "monster", name: "Monster Grip", grip: 0.35, price: 2000, color: "#FF5722" }
];

const NITRO_UPGRADES = [
  { id: "none", name: "No Nitro", boost: 0, price: 0, color: "#888" },
  { id: "small", name: "Mini Nitro", boost: 1.5, price: 600, color: "#4CAF50" },
  { id: "large", name: "Large Nitro", boost: 2.0, price: 1500, color: "#FF9800" },
  { id: "mega", name: "MEGA NITRO", boost: 3.0, price: 3000, color: "#F44336" }
];

const CAR_COLORS = ["#ff3333", "#3399ff", "#33ff33", "#ffff33", "#ff33ff", "#ff9900", "#00ffff", "#ffffff"];

function Obstacle({ x, y, emoji, size }) {
  return (
    <div style={{
      position: "absolute", left: x, top: y, fontSize: size || 28,
      transform: "translateX(-50%)", zIndex: 10,
      filter: "drop-shadow(0 4px 8px rgba(0,0,0,0.5))", pointerEvents: "none"
    }}>{emoji}</div>
  );
}

function Particle({ x, y, color, size }) {
  return (
    <div style={{
      position: "absolute", left: x, top: y, width: size, height: size,
      borderRadius: "50%", background: color, opacity: 0.8,
      pointerEvents: "none", zIndex: 5
    }} />
  );
}

export default function WildRacer() {
  const [screen, setScreen] = useState("menu");
  const [selectedTrack, setSelectedTrack] = useState("city");
  const [selectedCar, setSelectedCar] = useState(0);
  const [carColor, setCarColor] = useState("#ff3333");
  const [engine, setEngine] = useState("stock");
  const [tires, setTires] = useState("stock");
  const [nitroUpgrade, setNitroUpgrade] = useState("none");
  const [money, setMoney] = useState(3000);
  const [raceResults, setRaceResults] = useState(null);
  const [countdown, setCountdown] = useState(null);
  const keysRef = useRef({});
  const stateRef = useRef(null);
  const animFrameRef = useRef(null);
  const [, setRenderTick] = useState(0);

  const track = TRACKS[selectedTrack];
  const car = CAR_BODIES[selectedCar];
  const engineData = ENGINE_UPGRADES.find(e => e.id === engine);
  const tireData = TIRE_UPGRADES.find(t => t.id === tires);
  const nitroData = NITRO_UPGRADES.find(n => n.id === nitroUpgrade);

  const GAME_W = 480;
  const GAME_H = 600;
  const ROAD_LEFT = 80;
  const ROAD_RIGHT = 400;
  const ROAD_W = ROAD_RIGHT - ROAD_LEFT;

  const generateObstacles = useCallback(() => {
    return Array.from({ length: 12 }, () => ({
      id: Math.random(),
      x: ROAD_LEFT + 20 + Math.random() * (ROAD_W - 40),
      y: -200 - Math.random() * 4800,
      emoji: TRACKS[selectedTrack].obstacles[Math.floor(Math.random() * 4)],
      size: 24 + Math.random() * 16
    }));
  }, [selectedTrack]);

  const generateDecorations = useCallback(() => {
    return Array.from({ length: 20 }, (_, i) => ({
      id: Math.random(),
      x: Math.random() > 0.5 ? 10 + Math.random() * 60 : ROAD_RIGHT + 10 + Math.random() * 60,
      y: -100 - i * 250,
      emoji: TRACKS[selectedTrack].trees[Math.floor(Math.random() * 4)]
    }));
  }, [selectedTrack]);

  const generateRivals = () => [
    { id: 1, x: GAME_W / 2 - 60, y: GAME_H - 200, speed: 2 + Math.random() * 1.5, emoji: "🚗", color: "#4488ff", lane: 0 },
    { id: 2, x: GAME_W / 2 + 60, y: GAME_H - 300, speed: 1.8 + Math.random() * 1.5, emoji: "🚙", color: "#ff8844", lane: 1 }
  ];

  const initGameState = useCallback(() => {
    const baseSpeed = car.speed * engineData.bonus;
    return {
      playerX: GAME_W / 2,
      playerY: GAME_H - 120,
      speed: 0,
      maxSpeed: 6 + baseSpeed * 0.8,
      acceleration: 0.15 + baseSpeed * 0.02,
      handling: car.handling / 10 + tireData.grip + 0.05,
      nitroActive: false,
      nitroFuel: nitroData.boost > 0 ? 100 : 0,
      nitroMax: 100,
      roadOffset: 0,
      score: 0,
      distance: 0,
      lap: 1,
      totalLaps: 3,
      finished: false,
      obstacles: generateObstacles(),
      decorations: generateDecorations(),
      particles: [],
      rivals: generateRivals(),
      time: 0,
      coins: 0
    };
  }, [car, engineData, tireData, nitroData, generateObstacles, generateDecorations]);

  useEffect(() => {
    const handleKey = (e) => { keysRef.current[e.code] = e.type === "keydown"; };
    window.addEventListener("keydown", handleKey);
    window.addEventListener("keyup", handleKey);
    return () => { window.removeEventListener("keydown", handleKey); window.removeEventListener("keyup", handleKey); };
  }, []);

  const startGameLoop = useCallback(() => {
    const loop = () => {
      if (!stateRef.current) return;
      const s = stateRef.current;
      const keys = keysRef.current;
      if (s.finished) {
        setTimeout(() => {
          setRaceResults({ time: s.time, score: s.score, coins: s.coins });
          setScreen("results");
          setMoney(prev => prev + s.coins);
        }, 1000);
        return;
      }
      const trackGrip = TRACKS[selectedTrack].grip;
      if (keys["ArrowUp"] || keys["KeyW"]) {
        s.speed = Math.min(s.maxSpeed, s.speed + s.acceleration);
      } else {
        s.speed = Math.max(0, s.speed - 0.08);
      }
      if ((keys["Space"] || keys["ShiftLeft"]) && s.nitroFuel > 0 && nitroData.boost > 0) {
        s.nitroActive = true;
        s.nitroFuel = Math.max(0, s.nitroFuel - 1.5);
        s.speed = Math.min(s.maxSpeed * nitroData.boost * 0.6, s.speed + s.maxSpeed * (nitroData.boost - 1) * 0.05);
      } else {
        s.nitroActive = false;
      }
      const steerAmount = s.handling * trackGrip * (s.speed / s.maxSpeed + 0.3);
      if (keys["ArrowLeft"] || keys["KeyA"]) s.playerX -= steerAmount * 5;
      if (keys["ArrowRight"] || keys["KeyD"]) s.playerX += steerAmount * 5;
      s.playerX = Math.max(ROAD_LEFT + 20, Math.min(ROAD_RIGHT - 20, s.playerX));
      s.roadOffset = (s.roadOffset + s.speed * 3) % 80;
      s.distance += s.speed;
      s.time += 1 / 60;
      if (s.distance > 5000 * s.lap) {
        s.lap++;
        s.coins += 200;
        if (s.lap > s.totalLaps) { s.finished = true; stateRef.current = { ...s }; setRenderTick(t => t + 1); return; }
      }
      s.obstacles = s.obstacles.map(obs => {
        const ny = obs.y + s.speed * 3;
        if (ny > GAME_H + 50) return { ...obs, y: -200 - Math.random() * 300, x: ROAD_LEFT + 20 + Math.random() * (ROAD_W - 40), emoji: TRACKS[selectedTrack].obstacles[Math.floor(Math.random() * 4)] };
        if (Math.abs(obs.x - s.playerX) < 25 && Math.abs(ny - s.playerY) < 25) {
          s.speed *= 0.3;
          s.coins = Math.max(0, s.coins - 50);
          for (let i = 0; i < 8; i++) s.particles.push({ id: Math.random(), x: s.playerX + (Math.random() - 0.5) * 40, y: s.playerY + (Math.random() - 0.5) * 40, color: "#ff4444", size: 4 + Math.random() * 8, life: 30 });
          return { ...obs, y: -500 };
        }
        return { ...obs, y: ny };
      });
      s.decorations = s.decorations.map(dec => {
        const ny = dec.y + s.speed * 3;
        return ny > GAME_H + 50 ? { ...dec, y: -100 - Math.random() * 200 } : { ...dec, y: ny };
      });
      s.rivals = s.rivals.map(rival => {
        const ny = rival.y + rival.speed + s.speed * 0.3;
        const tx = [GAME_W / 2 - 60, GAME_W / 2 + 60][rival.lane];
        rival.x += (tx - rival.x) * 0.05;
        if (Math.random() < 0.005) rival.lane = rival.lane === 0 ? 1 : 0;
        return ny > GAME_H + 100 ? { ...rival, y: -150 - Math.random() * 200 } : { ...rival, y: ny };
      });
      s.particles = s.particles.map(p => ({ ...p, life: p.life - 1, y: p.y - 1 })).filter(p => p.life > 0);
      if (s.nitroActive) s.particles.push({ id: Math.random(), x: s.playerX + (Math.random() - 0.5) * 20, y: s.playerY + 20 + Math.random() * 20, color: ["#ff4400", "#ff8800", "#ffff00"][Math.floor(Math.random() * 3)], size: 3 + Math.random() * 6, life: 15 });
      if (s.speed > 3) s.particles.push({ id: Math.random(), x: s.playerX + (Math.random() - 0.5) * 30, y: s.playerY + 15, color: TRACKS[selectedTrack].particleColor, size: 2 + Math.random() * 4, life: 10 });
      if (Math.random() < 0.01 * s.speed) s.coins += 10;
      s.score = Math.floor(s.distance * 0.1 + s.coins);
      stateRef.current = { ...s };
      setRenderTick(t => t + 1);
      animFrameRef.current = requestAnimationFrame(loop);
    };
    animFrameRef.current = requestAnimationFrame(loop);
  }, [selectedTrack, nitroData]);

  const startRace = useCallback(() => {
    if (animFrameRef.current) cancelAnimationFrame(animFrameRef.current);
    stateRef.current = initGameState();
    setScreen("race");
    setCountdown(3);
    let cnt = 3;
    const cdInterval = setInterval(() => {
      cnt--;
      if (cnt <= 0) { clearInterval(cdInterval); setCountdown(null); startGameLoop(); }
      else setCountdown(cnt);
    }, 1000);
  }, [initGameState, startGameLoop]);

  useEffect(() => { return () => { if (animFrameRef.current) cancelAnimationFrame(animFrameRef.current); }; }, []);

  const s = stateRef.current;
  const handleTouch = (dir, active) => { keysRef.current[dir] = active; };

  // ── MENU ──
  if (screen === "menu") return (
    <div style={{ minHeight: "100vh", background: "linear-gradient(135deg, #0a0a0a 0%, #1a0a0a 50%, #0a0a1a 100%)", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", fontFamily: "'Courier New', monospace", color: "#fff", overflow: "hidden", position: "relative" }}>
      <style>{`@keyframes slide{from{transform:translateY(-100px);opacity:0}to{transform:translateY(100vh);opacity:1}}@keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.05)}}@keyframes nitroFlame{0%,100%{transform:scaleY(1)rotate(-2deg)}50%{transform:scaleY(1.4)rotate(2deg)}}@keyframes countdownPulse{0%{transform:scale(0.5);opacity:0}50%{transform:scale(1.2);opacity:1}100%{transform:scale(1);opacity:1}}@keyframes trophy{0%,100%{transform:rotate(-10deg)scale(1)}50%{transform:rotate(10deg)scale(1.1)}}.upg-btn:hover{transform:scale(1.03);box-shadow:0 0 15px rgba(255,150,0,0.5)!important}`}</style>
      <div style={{ position: "absolute", inset: 0, overflow: "hidden", pointerEvents: "none" }}>
        {[...Array(20)].map((_, i) => <div key={i} style={{ position: "absolute", left: `${(i * 17) % 100}%`, top: `${(i * 23) % 100}%`, width: 2, height: `${20 + (i * 7) % 60}px`, background: `linear-gradient(transparent,${["#ff3333", "#3399ff", "#ffff00"][i % 3]}33,transparent)`, animation: `slide ${1 + (i % 3) * 0.5}s linear infinite`, animationDelay: `${(i * 0.3) % 2}s` }} />)}
      </div>
      <div style={{ textAlign: "center", position: "relative", zIndex: 1 }}>
        <div style={{ fontSize: 80, animation: "pulse 2s ease-in-out infinite" }}>🏎️</div>
        <h1 style={{ fontSize: 48, fontWeight: 900, letterSpacing: 4, margin: 0, background: "linear-gradient(90deg,#ff3333,#ff9900,#ffff00,#ff9900,#ff3333)", backgroundSize: "200%", WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent", animation: "pulse 1.5s ease-in-out infinite" }}>WILD RACER</h1>
        <p style={{ color: "#ff9900", letterSpacing: 8, fontSize: 12, marginTop: 4 }}>STREET LEGENDS</p>
        <div style={{ marginTop: 40, display: "flex", flexDirection: "column", gap: 12 }}>
          {[
            { label: "🔧 GARASI & MODIFIKASI", action: () => setScreen("garage") },
            { label: "🏁 PILIH LAPANGAN", action: () => setScreen("trackSelect") },
            { label: "🚀 MULAI BALAPAN!", action: startRace, hi: true }
          ].map((btn, i) => (
            <button key={i} onClick={btn.action} style={{ padding: "14px 40px", fontSize: 16, fontWeight: 700, fontFamily: "'Courier New',monospace", letterSpacing: 2, border: `2px solid ${btn.hi ? "#ff9900" : "#ff3333"}`, borderRadius: 4, background: btn.hi ? "linear-gradient(135deg,#ff3300,#ff9900)" : "rgba(255,50,50,0.1)", color: "#fff", cursor: "pointer", boxShadow: btn.hi ? "0 0 20px #ff990066" : "none" }}>{btn.label}</button>
          ))}
        </div>
        <div style={{ marginTop: 24, padding: "8px 20px", background: "rgba(255,200,0,0.15)", borderRadius: 4, border: "1px solid #ff9900" }}>
          <span style={{ color: "#ffd700", fontSize: 18 }}>💰 {money.toLocaleString()} Koin</span>
        </div>
        <div style={{ marginTop: 20, fontSize: 11, color: "#666", lineHeight: 1.8 }}>↑/W = Gas &nbsp;|&nbsp; ←/A/→/D = Kemudi &nbsp;|&nbsp; SPACE/SHIFT = Nitro</div>
      </div>
    </div>
  );

  // ── GARAGE ──
  if (screen === "garage") return (
    <div style={{ minHeight: "100vh", background: "linear-gradient(135deg,#0d0d0d 0%,#1a1200 100%)", fontFamily: "'Courier New',monospace", color: "#fff", padding: 20, overflowY: "auto" }}>
      <div style={{ maxWidth: 600, margin: "0 auto" }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 24 }}>
          <h2 style={{ margin: 0, color: "#ff9900", fontSize: 24, letterSpacing: 3 }}>🔧 GARASI</h2>
          <div>
            <span style={{ color: "#ffd700", fontSize: 16 }}>💰 {money.toLocaleString()}</span>
            <button onClick={() => setScreen("menu")} style={{ marginLeft: 16, padding: "6px 16px", background: "rgba(255,50,50,0.2)", border: "1px solid #ff3333", color: "#ff3333", cursor: "pointer", fontFamily: "'Courier New',monospace", borderRadius: 4 }}>← KEMBALI</button>
          </div>
        </div>
        {/* Preview */}
        <div style={{ background: "rgba(255,150,0,0.08)", border: "1px solid #ff9900", borderRadius: 8, padding: 20, textAlign: "center", marginBottom: 20 }}>
          <div style={{ fontSize: 72, filter: `drop-shadow(0 0 20px ${carColor})` }}>{car.emoji}</div>
          <div style={{ fontSize: 20, fontWeight: 700, color: carColor }}>{car.name}</div>
          <div style={{ fontSize: 12, color: "#888", marginTop: 4 }}>{car.desc}</div>
          <div style={{ display: "flex", justifyContent: "center", gap: 20, marginTop: 12 }}>
            {[{ label: "SPEED", val: Math.min(10, car.speed + (engineData.bonus > 1 ? 2 : 0)) }, { label: "HANDLING", val: Math.min(10, car.handling + (tireData.grip > 0 ? 2 : 0)) }, { label: "NITRO", val: nitroData.boost > 0 ? Math.min(10, Math.round(nitroData.boost * 3)) : 0 }].map(stat => (
              <div key={stat.label} style={{ textAlign: "center" }}>
                <div style={{ fontSize: 10, color: "#888", letterSpacing: 2 }}>{stat.label}</div>
                <div style={{ display: "flex", gap: 2, marginTop: 4 }}>
                  {[...Array(10)].map((_, i) => <div key={i} style={{ width: 8, height: 14, borderRadius: 2, background: i < stat.val ? "#ff9900" : "#333" }} />)}
                </div>
              </div>
            ))}
          </div>
        </div>
        {/* Car Body */}
        <Section title="🚗 BODI MOBIL">
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>
            {CAR_BODIES.map((c, i) => (
              <button key={c.id} className="upg-btn" onClick={() => setSelectedCar(i)} style={{ padding: "12px 8px", background: selectedCar === i ? "rgba(255,150,0,0.2)" : "rgba(255,255,255,0.05)", border: `2px solid ${selectedCar === i ? "#ff9900" : "#333"}`, borderRadius: 6, color: "#fff", cursor: "pointer", fontFamily: "'Courier New',monospace", transition: "all 0.2s" }}>
                <div style={{ fontSize: 28 }}>{c.emoji}</div>
                <div style={{ fontSize: 12, fontWeight: 700, color: selectedCar === i ? "#ff9900" : "#fff" }}>{c.name}</div>
                <div style={{ fontSize: 10, color: "#888" }}>{c.desc}</div>
              </button>
            ))}
          </div>
        </Section>
        {/* Color */}
        <Section title="🎨 WARNA MOBIL">
          <div style={{ display: "flex", gap: 10, flexWrap: "wrap" }}>
            {CAR_COLORS.map(c => <div key={c} onClick={() => setCarColor(c)} style={{ width: 36, height: 36, borderRadius: "50%", background: c, cursor: "pointer", border: carColor === c ? "3px solid #fff" : "3px solid transparent", boxShadow: carColor === c ? `0 0 12px ${c}` : "none", transition: "all 0.2s" }} />)}
          </div>
        </Section>
        {/* Engine */}
        <Section title="⚙️ MESIN">
          <UpgradeGrid items={ENGINE_UPGRADES} selected={engine} current={engine} money={money} onSelect={(id) => {
            const items = ENGINE_UPGRADES;
            const cost = items.find(e => e.id === id).price - items.find(e => e.id === engine).price;
            if (cost <= money || cost <= 0) { setEngine(id); setMoney(m => m - Math.max(0, cost)); }
          }} />
        </Section>
        {/* Tires */}
        <Section title="🛞 BAN">
          <UpgradeGrid items={TIRE_UPGRADES} selected={tires} current={tires} money={money} onSelect={(id) => {
            const items = TIRE_UPGRADES;
            const cost = items.find(t => t.id === id).price - items.find(t => t.id === tires).price;
            if (cost <= money || cost <= 0) { setTires(id); setMoney(m => m - Math.max(0, cost)); }
          }} />
        </Section>
        {/* Nitro */}
        <Section title="🔥 NITRO">
          <UpgradeGrid items={NITRO_UPGRADES} selected={nitroUpgrade} current={nitroUpgrade} money={money} onSelect={(id) => {
            const items = NITRO_UPGRADES;
            const cost = items.find(n => n.id === id).price - items.find(n => n.id === nitroUpgrade).price;
            if (cost <= money || cost <= 0) { setNitroUpgrade(id); setMoney(m => m - Math.max(0, cost)); }
          }} />
        </Section>
        <button onClick={() => setScreen("trackSelect")} style={{ width: "100%", padding: "16px", marginTop: 8, background: "linear-gradient(135deg,#ff3300,#ff9900)", border: "none", borderRadius: 8, color: "#fff", fontSize: 18, fontWeight: 700, letterSpacing: 3, fontFamily: "'Courier New',monospace", cursor: "pointer" }}>PILIH LAPANGAN →</button>
      </div>
    </div>
  );

  // ── TRACK SELECT ──
  if (screen === "trackSelect") return (
    <div style={{ minHeight: "100vh", background: "linear-gradient(135deg,#0a0a0a 0%,#0a0a1a 100%)", fontFamily: "'Courier New',monospace", color: "#fff", padding: 20 }}>
      <div style={{ maxWidth: 600, margin: "0 auto" }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 24 }}>
          <h2 style={{ margin: 0, color: "#3399ff", fontSize: 24, letterSpacing: 3 }}>🏁 PILIH LAPANGAN</h2>
          <button onClick={() => setScreen("menu")} style={{ padding: "6px 16px", background: "rgba(50,150,255,0.1)", border: "1px solid #3399ff", color: "#3399ff", cursor: "pointer", fontFamily: "'Courier New',monospace", borderRadius: 4 }}>← KEMBALI</button>
        </div>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16 }}>
          {Object.entries(TRACKS).map(([id, t]) => (
            <button key={id} onClick={() => setSelectedTrack(id)} style={{ padding: 20, background: selectedTrack === id ? t.bg : "rgba(255,255,255,0.05)", border: `2px solid ${selectedTrack === id ? t.ambience : "#333"}`, borderRadius: 12, color: "#fff", cursor: "pointer", fontFamily: "'Courier New',monospace", transition: "all 0.3s", textAlign: "left", boxShadow: selectedTrack === id ? `0 0 20px ${t.ambience}44` : "none" }}>
              <div style={{ fontSize: 40, marginBottom: 8 }}>{t.obstacles[0]}</div>
              <div style={{ fontSize: 14, fontWeight: 700, color: selectedTrack === id ? t.ambience : "#fff" }}>{t.name}</div>
              <div style={{ fontSize: 10, color: "#aaa", marginTop: 4 }}>Permukaan: {t.surface}</div>
              <div style={{ fontSize: 10, color: "#888", marginTop: 2 }}>Grip: {"⭐".repeat(Math.round(t.grip * 5))}</div>
            </button>
          ))}
        </div>
        <div style={{ marginTop: 20, padding: 16, background: track.bg, border: `1px solid ${track.ambience}`, borderRadius: 8 }}>
          <div style={{ fontSize: 18, fontWeight: 700, color: track.ambience }}>{track.name}</div>
          <div style={{ fontSize: 12, color: "#ccc", marginTop: 8 }}>Permukaan: <b style={{ color: track.ambience }}>{track.surface}</b> &nbsp;|&nbsp; Grip: <b style={{ color: track.ambience }}>{Math.round(track.grip * 100)}%</b></div>
        </div>
        <button onClick={startRace} style={{ width: "100%", padding: "16px", marginTop: 16, background: "linear-gradient(135deg,#1144ff,#3399ff)", border: "none", borderRadius: 8, color: "#fff", fontSize: 18, fontWeight: 700, letterSpacing: 3, fontFamily: "'Courier New',monospace", cursor: "pointer", boxShadow: "0 0 20px #3399ff44" }}>🚀 MULAI BALAPAN!</button>
      </div>
    </div>
  );

  // ── RACE ──
  if (screen === "race" && s) {
    const lapProgress = Math.min(100, (s.distance % 5000) / 5000 * 100);
    return (
      <div style={{ minHeight: "100vh", background: "#0a0a0a", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", fontFamily: "'Courier New',monospace", userSelect: "none" }}>
        {/* HUD */}
        <div style={{ width: GAME_W, padding: "8px 12px", background: "rgba(0,0,0,0.9)", border: "1px solid #333", display: "flex", justifyContent: "space-between", alignItems: "center", fontSize: 12 }}>
          <div><div style={{ color: "#888" }}>LAP</div><div style={{ color: "#ff9900", fontSize: 20, fontWeight: 700 }}>{Math.min(s.lap, s.totalLaps)}/{s.totalLaps}</div></div>
          <div style={{ textAlign: "center" }}><div style={{ color: "#888" }}>SPEED</div><div style={{ color: s.nitroActive ? "#ff4400" : "#fff", fontSize: 20, fontWeight: 700 }}>{Math.round(s.speed * 30)} <span style={{ fontSize: 10 }}>km/h</span></div></div>
          <div style={{ textAlign: "center" }}><div style={{ color: "#888" }}>SCORE</div><div style={{ color: "#ffd700", fontSize: 16, fontWeight: 700 }}>⭐{s.score}</div></div>
          <div><div style={{ color: "#888" }}>WAKTU</div><div style={{ color: "#3399ff", fontSize: 16 }}>{Math.floor(s.time / 60)}:{String(Math.floor(s.time % 60)).padStart(2, "0")}</div></div>
        </div>
        {/* Progress bar */}
        <div style={{ width: GAME_W, height: 4, background: "#222" }}>
          <div style={{ width: `${lapProgress}%`, height: "100%", background: "linear-gradient(90deg,#ff3333,#ff9900)", transition: "width 0.1s" }} />
        </div>
        {/* Game area */}
        <div style={{ width: GAME_W, height: GAME_H, position: "relative", overflow: "hidden", background: track.bg }}>
          <div style={{ position: "absolute", top: 0, left: 0, right: 0, height: "35%", background: `radial-gradient(ellipse at 50% 0%,${track.ambience}22 0%,transparent 70%)` }} />
          {s.decorations.map(dec => <div key={dec.id} style={{ position: "absolute", left: dec.x, top: dec.y, fontSize: 26, filter: "drop-shadow(0 4px 8px rgba(0,0,0,0.5))", pointerEvents: "none", zIndex: 2 }}>{dec.emoji}</div>)}
          {/* Road */}
          <div style={{ position: "absolute", left: ROAD_LEFT, top: 0, width: ROAD_W, bottom: 0, background: track.road, boxShadow: `inset 0 0 30px rgba(0,0,0,0.5),0 0 20px ${track.ambience}22` }}>
            {[...Array(12)].map((_, i) => <div key={i} style={{ position: "absolute", left: "50%", top: ((i * 80) - s.roadOffset + 80) % (GAME_H + 80) - 40, width: 4, height: 40, background: track.roadLine, transform: "translateX(-50%)", borderRadius: 2, boxShadow: `0 0 8px ${track.roadLine}88` }} />)}
          </div>
          <div style={{ position: "absolute", left: ROAD_LEFT, top: 0, width: 4, bottom: 0, background: `linear-gradient(transparent,${track.ambience}44,transparent)` }} />
          <div style={{ position: "absolute", right: GAME_W - ROAD_RIGHT, top: 0, width: 4, bottom: 0, background: `linear-gradient(transparent,${track.ambience}44,transparent)` }} />
          {s.particles.map(p => <Particle key={p.id} {...p} />)}
          {s.obstacles.map(obs => <Obstacle key={obs.id} {...obs} />)}
          {s.rivals.map(rival => <div key={rival.id} style={{ position: "absolute", left: rival.x, top: rival.y, fontSize: 32, transform: "translateX(-50%)", zIndex: 15, filter: `drop-shadow(0 0 8px ${rival.color})` }}>{rival.emoji}</div>)}
          {/* Player */}
          <div style={{ position: "absolute", left: s.playerX, top: s.playerY, transform: "translateX(-50%)", zIndex: 20, fontSize: 40, filter: `drop-shadow(0 0 12px ${carColor})${s.nitroActive ? " drop-shadow(0 0 20px #ff4400)" : ""}` }}>
            {car.emoji}
            {s.nitroActive && <div style={{ position: "absolute", bottom: -15, left: "50%", transform: "translateX(-50%)", fontSize: 20, animation: "nitroFlame 0.1s ease-in-out infinite" }}>🔥</div>}
          </div>
          {/* Nitro bar */}
          {nitroData.boost > 0 && (
            <div style={{ position: "absolute", bottom: 8, left: 8, right: 8, zIndex: 30 }}>
              <div style={{ fontSize: 10, color: "#ff9900", marginBottom: 2 }}>NITRO {s.nitroActive ? "🔥" : ""}</div>
              <div style={{ height: 8, background: "#333", borderRadius: 4, overflow: "hidden" }}>
                <div style={{ width: `${(s.nitroFuel / s.nitroMax) * 100}%`, height: "100%", background: s.nitroActive ? "linear-gradient(90deg,#ff4400,#ff8800)" : "linear-gradient(90deg,#ff8800,#ffff00)", transition: "width 0.1s", boxShadow: s.nitroActive ? "0 0 10px #ff4400" : "none" }} />
              </div>
            </div>
          )}
          {/* Countdown */}
          {countdown !== null && (
            <div style={{ position: "absolute", inset: 0, background: "rgba(0,0,0,0.7)", display: "flex", alignItems: "center", justifyContent: "center", zIndex: 50, animation: "countdownPulse 0.8s ease" }}>
              <div style={{ fontSize: 120, fontWeight: 900, color: "#ff9900", textShadow: "0 0 40px #ff9900" }}>{countdown === 0 ? "GO!" : countdown}</div>
            </div>
          )}
          {/* Finish */}
          {s.finished && (
            <div style={{ position: "absolute", inset: 0, background: "rgba(0,0,0,0.85)", display: "flex", alignItems: "center", justifyContent: "center", zIndex: 50, flexDirection: "column" }}>
              <div style={{ fontSize: 60 }}>🏆</div>
              <div style={{ fontSize: 36, color: "#ffd700", fontWeight: 900 }}>FINISH!</div>
            </div>
          )}
        </div>
        {/* Touch controls */}
        <div style={{ width: GAME_W, padding: "12px 8px", background: "rgba(0,0,0,0.9)", display: "flex", justifyContent: "space-between", alignItems: "center", gap: 8 }}>
          <div style={{ display: "flex", gap: 8 }}>
            <TouchBtn label="◀" onDown={() => handleTouch("ArrowLeft", true)} onUp={() => handleTouch("ArrowLeft", false)} />
            <TouchBtn label="▶" onDown={() => handleTouch("ArrowRight", true)} onUp={() => handleTouch("ArrowRight", false)} />
          </div>
          <TouchBtn label="⬆ GAS" onDown={() => handleTouch("ArrowUp", true)} onUp={() => handleTouch("ArrowUp", false)} wide />
          <TouchBtn label="🔥 NITRO" onDown={() => handleTouch("Space", true)} onUp={() => handleTouch("Space", false)} disabled={nitroData.boost === 0} color="#ff4400" />
        </div>
        <button onClick={() => { if (animFrameRef.current) cancelAnimationFrame(animFrameRef.current); stateRef.current = null; setScreen("menu"); }} style={{ marginTop: 8, padding: "6px 20px", background: "rgba(255,50,50,0.1)", border: "1px solid #ff3333", color: "#ff3333", cursor: "pointer", fontFamily: "'Courier New',monospace", borderRadius: 4, fontSize: 12 }}>✕ KELUAR</button>
      </div>
    );
  }

  // ── RESULTS ──
  if (screen === "results") return (
    <div style={{ minHeight: "100vh", background: "linear-gradient(135deg,#0a0a00 0%,#1a1000 100%)", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", fontFamily: "'Courier New',monospace", color: "#fff" }}>
      <div style={{ textAlign: "center", padding: 40 }}>
        <div style={{ fontSize: 80, animation: "trophy 1.5s ease-in-out infinite" }}>🏆</div>
        <h2 style={{ color: "#ffd700", fontSize: 32, letterSpacing: 4 }}>RACE SELESAI!</h2>
        <div style={{ background: "rgba(255,200,0,0.1)", border: "1px solid #ffd700", borderRadius: 12, padding: 24, marginTop: 16, minWidth: 280 }}>
          {[
            { label: "🏁 LAPANGAN", val: track.name },
            { label: "🚗 MOBIL", val: car.name },
            { label: "⏱️ WAKTU", val: `${Math.floor(raceResults?.time / 60)}:${String(Math.floor(raceResults?.time % 60)).padStart(2, "0")}` },
            { label: "⭐ SCORE", val: raceResults?.score?.toLocaleString() },
            { label: "💰 KOIN DIDAPAT", val: `+${raceResults?.coins?.toLocaleString()}` }
          ].map(item => (
            <div key={item.label} style={{ display: "flex", justifyContent: "space-between", borderBottom: "1px solid #333", padding: "8px 0" }}>
              <span style={{ color: "#888" }}>{item.label}</span>
              <span style={{ color: "#ffd700", fontWeight: 700 }}>{item.val}</span>
            </div>
          ))}
          <div style={{ marginTop: 16, color: "#fff", fontSize: 14 }}>Total Koin: <span style={{ color: "#ffd700", fontWeight: 900, fontSize: 20 }}>💰 {money.toLocaleString()}</span></div>
        </div>
        <div style={{ marginTop: 24, display: "flex", gap: 12, justifyContent: "center" }}>
          <button onClick={startRace} style={{ padding: "12px 24px", background: "linear-gradient(135deg,#ff3300,#ff9900)", border: "none", borderRadius: 8, color: "#fff", fontSize: 14, fontWeight: 700, letterSpacing: 2, fontFamily: "'Courier New',monospace", cursor: "pointer" }}>🔄 ULANG</button>
          <button onClick={() => setScreen("menu")} style={{ padding: "12px 24px", background: "rgba(255,255,255,0.1)", border: "1px solid #666", borderRadius: 8, color: "#fff", fontSize: 14, fontWeight: 700, letterSpacing: 2, fontFamily: "'Courier New',monospace", cursor: "pointer" }}>🏠 MENU</button>
        </div>
      </div>
    </div>
  );

  return null;
}

function Section({ title, children }) {
  return (
    <div style={{ marginBottom: 20 }}>
      <div style={{ fontSize: 13, letterSpacing: 3, color: "#ff9900", marginBottom: 10, borderBottom: "1px solid #333", paddingBottom: 6 }}>{title}</div>
      {children}
    </div>
  );
}

function UpgradeGrid({ items, selected, current, money, onSelect }) {
  const currentItem = items.find(i => i.id === current);
  return (
    <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>
      {items.map(item => {
        const cost = item.price - currentItem.price;
        const affordable = cost <= money || cost <= 0;
        return (
          <button key={item.id} className="upg-btn" onClick={() => affordable && onSelect(item.id)} style={{ padding: "10px 8px", background: selected === item.id ? `${item.color}22` : "rgba(255,255,255,0.04)", border: `2px solid ${selected === item.id ? item.color : "#333"}`, borderRadius: 6, color: affordable ? "#fff" : "#555", cursor: affordable ? "pointer" : "not-allowed", fontFamily: "'Courier New',monospace", transition: "all 0.2s", textAlign: "left", opacity: affordable ? 1 : 0.6 }}>
            <div style={{ fontSize: 13, fontWeight: 700, color: selected === item.id ? item.color : "#fff" }}>{item.name}</div>
            <div style={{ fontSize: 11, color: "#888", marginTop: 2 }}>{item.price === 0 ? "GRATIS" : cost > 0 ? `💰 ${cost}` : "✓ Aktif"}</div>
          </button>
        );
      })}
    </div>
  );
}

function TouchBtn({ label, onDown, onUp, wide, disabled, color }) {
  return (
    <button onPointerDown={onDown} onPointerUp={onUp} onPointerLeave={onUp} disabled={disabled} style={{ padding: wide ? "14px 28px" : "14px 18px", background: disabled ? "#111" : color ? `${color}33` : "rgba(255,255,255,0.1)", border: `2px solid ${disabled ? "#222" : color || "#555"}`, borderRadius: 8, color: disabled ? "#333" : "#fff", fontWeight: 700, fontSize: 14, cursor: disabled ? "not-allowed" : "pointer", fontFamily: "'Courier New',monospace", touchAction: "none", userSelect: "none", boxShadow: color && !disabled ? `0 0 10px ${color}44` : "none" }}>
      {label}
    </button>
  );
}
