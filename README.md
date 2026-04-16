import { useState, useEffect, useRef } from "react";

const THEMES = [
  { id: "fe", label: "Fe", emoji: "✨", color: "#C9A84C" },
  { id: "esperanza", label: "Esperanza", emoji: "🌅", color: "#E8845A" },
  { id: "amor", label: "Amor", emoji: "❤️", color: "#C96B7A" },
  { id: "gracia", label: "Gracia", emoji: "🕊️", color: "#7A9EC4" },
  { id: "perdón", label: "Perdón", emoji: "🌿", color: "#6BAF8A" },
  { id: "gozo", label: "Gozo", emoji: "☀️", color: "#D4A843" },
  { id: "paz", label: "Paz", emoji: "🌊", color: "#5B8FA8" },
  { id: "sabiduría", label: "Sabiduría", emoji: "📜", color: "#8B7BA8" },
  { id: "fortaleza", label: "Fortaleza", emoji: "🏔️", color: "#7A8E7C" },
  { id: "fidelidad", label: "Fidelidad", emoji: "🔑", color: "#A87D5A" },
  { id: "humildad", label: "Humildad", emoji: "🌾", color: "#9BAF84" },
  { id: "provisión", label: "Provisión", emoji: "🍞", color: "#C4956A" },
  { id: "oración", label: "Oración", emoji: "🙏", color: "#9B84A8" },
  { id: "propósito", label: "Propósito", emoji: "🧭", color: "#7AA8A0" },
  { id: "renovación", label: "Renovación", emoji: "🌱", color: "#84A87A" },
  { id: "eternidad", label: "Eternidad", emoji: "⭐", color: "#8496C4" },
];

const getDailyThemeIndex = () => {
  const today = new Date();
  const dayOfYear = Math.floor((today - new Date(today.getFullYear(), 0, 0)) / 86400000);
  return dayOfYear % THEMES.length;
};

const formatDate = () => {
  return new Date().toLocaleDateString("es-ES", {
    weekday: "long", year: "numeric", month: "long", day: "numeric",
  });
};

export default function Devocional() {
  const dailyIndex = getDailyThemeIndex();
  const [selectedTheme, setSelectedTheme] = useState(THEMES[dailyIndex]);
  const [devotional, setDevotional] = useState(null);
  const [loading, setLoading] = useState(false);
  const [prayerOpen, setPrayerOpen] = useState(false);
  const [showThemes, setShowThemes] = useState(false);
  const [fadeIn, setFadeIn] = useState(false);
  const hasFetched = useRef(false);

  const generateDevotional = async (theme) => {
    setLoading(true);
    setDevotional(null);
    setPrayerOpen(false);
    setFadeIn(false);

    const prompt = `Eres un pastor cristiano con profundo conocimiento bíblico y corazón pastoral. 
Genera un devocional completo sobre el tema: "${theme.label}".

Responde ÚNICAMENTE con un objeto JSON con esta estructura exacta, sin texto adicional ni backticks:
{
  "versiculo": "El texto completo del versículo bíblico",
  "referencia": "Libro Capítulo:Versículo (ej: Juan 3:16)",
  "reflexion1": "Primer párrafo de reflexión: contextualiza el versículo en la vida cotidiana. Debe ser cálido y cercano. 3-4 oraciones.",
  "reflexion2": "Segundo párrafo de reflexión: profundiza en el significado espiritual. Conecta con la experiencia humana. 3-4 oraciones.",
  "reflexion3": "Tercer párrafo de reflexión: aplica prácticamente el mensaje. Da una invitación concreta al lector. 3-4 oraciones.",
  "oracion": "Una oración personal en primera persona, íntima y sincera, de 5-6 oraciones, dirigida a Dios sobre el tema ${theme.label}. Debe comenzar con 'Señor,' o 'Padre,'."
}`;

    try {
      const response = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 1000,
          messages: [{ role: "user", content: prompt }],
        }),
      });
      const data = await response.json();
      const text = data.content?.map(i => i.text || "").join("") || "";
      const clean = text.replace(/```json|```/g, "").trim();
      const parsed = JSON.parse(clean);
      setDevotional(parsed);
      setTimeout(() => setFadeIn(true), 50);
    } catch (e) {
      setDevotional({ error: "No se pudo cargar el devocional. Intenta de nuevo." });
    }
    setLoading(false);
  };

  useEffect(() => {
    if (!hasFetched.current) {
      hasFetched.current = true;
      generateDevotional(selectedTheme);
    }
  }, []);

  const handleThemeSelect = (theme) => {
    setSelectedTheme(theme);
    setShowThemes(false);
    generateDevotional(theme);
  };

  const accentColor = selectedTheme.color;

  return (
    <>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400&family=Crimson+Pro:ital,wght@0,300;0,400;1,300;1,400&family=Playfair+Display:wght@400;500&display=swap');

        * { box-sizing: border-box; margin: 0; padding: 0; }

        body { background: #F5EFE6; }

        .devo-root {
          min-height: 100vh;
          background: #F5EFE6;
          background-image: 
            radial-gradient(ellipse at 20% 20%, rgba(201,168,76,0.08) 0%, transparent 60%),
            radial-gradient(ellipse at 80% 80%, rgba(169,132,100,0.1) 0%, transparent 60%);
          font-family: 'Crimson Pro', Georgia, serif;
          color: #2C1810;
          padding: 0 0 60px 0;
        }

        .devo-header {
          text-align: center;
          padding: 44px 24px 20px;
          position: relative;
        }

        .devo-ornament {
          display: flex;
          align-items: center;
          justify-content: center;
          gap: 16px;
          margin-bottom: 10px;
        }

        .devo-ornament-line {
          height: 1px;
          width: 60px;
          background: linear-gradient(90deg, transparent, var(--accent));
        }

        .devo-ornament-line.right {
          background: linear-gradient(270deg, transparent, var(--accent));
        }

        .devo-title {
          font-family: 'Cormorant Garamond', Georgia, serif;
          font-size: clamp(32px, 7vw, 52px);
          font-weight: 300;
          letter-spacing: 0.05em;
          color: #1C0F08;
          line-height: 1.1;
        }

        .devo-subtitle {
          font-family: 'Crimson Pro', serif;
          font-size: 13px;
          letter-spacing: 0.18em;
          text-transform: uppercase;
          color: #8B6F5A;
          margin-top: 6px;
        }

        .devo-date {
          font-family: 'Cormorant Garamond', serif;
          font-size: 15px;
          font-style: italic;
          color: #9B7E6A;
          margin-top: 8px;
          letter-spacing: 0.02em;
        }

        /* Theme selector */
        .theme-section {
          padding: 0 20px 24px;
          max-width: 680px;
          margin: 0 auto;
        }

        .theme-toggle {
          width: 100%;
          display: flex;
          align-items: center;
          justify-content: space-between;
          background: rgba(255,255,255,0.55);
          border: 1px solid rgba(201,168,76,0.25);
          border-radius: 14px;
          padding: 14px 20px;
          cursor: pointer;
          backdrop-filter: blur(8px);
          transition: all 0.2s ease;
          font-family: 'Crimson Pro', serif;
        }

        .theme-toggle:hover {
          background: rgba(255,255,255,0.75);
          border-color: var(--accent);
        }

        .theme-toggle-left {
          display: flex;
          align-items: center;
          gap: 12px;
        }

        .theme-emoji { font-size: 20px; }

        .theme-toggle-label {
          font-size: 12px;
          letter-spacing: 0.15em;
          text-transform: uppercase;
          color: #8B6F5A;
        }

        .theme-toggle-name {
          font-family: 'Cormorant Garamond', serif;
          font-size: 22px;
          font-weight: 500;
          color: #1C0F08;
        }

        .theme-arrow {
          color: var(--accent);
          font-size: 18px;
          transition: transform 0.25s ease;
        }

        .theme-arrow.open { transform: rotate(180deg); }

        .theme-grid {
          display: grid;
          grid-template-columns: repeat(4, 1fr);
          gap: 8px;
          margin-top: 10px;
          overflow: hidden;
          max-height: 0;
          opacity: 0;
          transition: max-height 0.35s ease, opacity 0.3s ease;
        }

        .theme-grid.open {
          max-height: 400px;
          opacity: 1;
        }

        .theme-chip {
          display: flex;
          flex-direction: column;
          align-items: center;
          gap: 4px;
          padding: 10px 6px;
          border-radius: 12px;
          cursor: pointer;
          background: rgba(255,255,255,0.5);
          border: 1px solid rgba(0,0,0,0.06);
          transition: all 0.2s ease;
          font-family: 'Crimson Pro', serif;
        }

        .theme-chip:hover {
          background: rgba(255,255,255,0.9);
          transform: translateY(-1px);
        }

        .theme-chip.active {
          background: rgba(255,255,255,0.9);
          border-color: var(--chip-color);
          box-shadow: 0 2px 12px rgba(0,0,0,0.08);
        }

        .theme-chip-emoji { font-size: 18px; }

        .theme-chip-name {
          font-size: 12px;
          color: #5A3E2B;
          font-weight: 400;
          text-align: center;
        }

        /* Card */
        .devo-card {
          max-width: 680px;
          margin: 0 auto;
          padding: 0 20px;
          opacity: 0;
          transform: translateY(14px);
          transition: opacity 0.6s ease, transform 0.6s ease;
        }

        .devo-card.visible {
          opacity: 1;
          transform: translateY(0);
        }

        .verse-block {
          background: linear-gradient(135deg, rgba(255,255,255,0.85), rgba(255,252,245,0.8));
          border-radius: 20px;
          border: 1px solid rgba(201,168,76,0.2);
          padding: 32px 30px;
          margin-bottom: 20px;
          position: relative;
          overflow: hidden;
          box-shadow: 0 4px 30px rgba(44,24,16,0.07);
        }

        .verse-block::before {
          content: '"';
          position: absolute;
          top: -10px;
          left: 18px;
          font-family: 'Cormorant Garamond', serif;
          font-size: 120px;
          color: var(--accent);
          opacity: 0.12;
          line-height: 1;
          pointer-events: none;
        }

        .verse-label {
          display: flex;
          align-items: center;
          gap: 8px;
          font-size: 11px;
          letter-spacing: 0.2em;
          text-transform: uppercase;
          color: var(--accent);
          font-family: 'Crimson Pro', serif;
          margin-bottom: 16px;
        }

        .verse-dot {
          width: 5px; height: 5px;
          border-radius: 50%;
          background: var(--accent);
          flex-shrink: 0;
        }

        .verse-text {
          font-family: 'Cormorant Garamond', serif;
          font-size: clamp(20px, 4vw, 27px);
          font-weight: 400;
          font-style: italic;
          line-height: 1.55;
          color: #1C0F08;
          position: relative;
          z-index: 1;
        }

        .verse-ref {
          margin-top: 14px;
          font-family: 'Cormorant Garamond', serif;
          font-size: 16px;
          font-weight: 500;
          color: var(--accent);
          letter-spacing: 0.03em;
        }

        .reflection-block {
          background: rgba(255,255,255,0.6);
          border-radius: 20px;
          border: 1px solid rgba(0,0,0,0.06);
          padding: 28px 28px;
          margin-bottom: 16px;
          box-shadow: 0 2px 20px rgba(44,24,16,0.04);
        }

        .reflection-label {
          display: flex;
          align-items: center;
          gap: 10px;
          font-size: 11px;
          letter-spacing: 0.2em;
          text-transform: uppercase;
          color: #8B6F5A;
          font-family: 'Crimson Pro', serif;
          margin-bottom: 18px;
        }

        .refl-line {
          flex: 1;
          height: 1px;
          background: linear-gradient(90deg, rgba(139,111,90,0.3), transparent);
        }

        .reflection-p {
          font-size: clamp(16px, 3.2vw, 18px);
          line-height: 1.8;
          color: #3A2218;
          margin-bottom: 16px;
          font-weight: 300;
        }

        .reflection-p:last-child { margin-bottom: 0; }

        .reflection-separator {
          display: flex;
          align-items: center;
          justify-content: center;
          my: 12px;
          margin: 14px 0;
          gap: 8px;
          color: var(--accent);
          opacity: 0.4;
          font-size: 12px;
        }

        /* Prayer */
        .prayer-block {
          background: linear-gradient(135deg, rgba(255,255,255,0.7), rgba(250,246,240,0.7));
          border-radius: 20px;
          border: 1px solid rgba(201,168,76,0.2);
          overflow: hidden;
          margin-bottom: 24px;
          box-shadow: 0 2px 20px rgba(44,24,16,0.05);
        }

        .prayer-toggle {
          width: 100%;
          display: flex;
          align-items: center;
          justify-content: space-between;
          padding: 22px 28px;
          background: transparent;
          border: none;
          cursor: pointer;
          font-family: 'Crimson Pro', serif;
          text-align: left;
        }

        .prayer-toggle-left {
          display: flex;
          align-items: center;
          gap: 14px;
        }

        .prayer-icon {
          font-size: 22px;
          line-height: 1;
        }

        .prayer-toggle-text {
          font-family: 'Cormorant Garamond', serif;
          font-size: 20px;
          font-weight: 500;
          color: #1C0F08;
        }

        .prayer-toggle-sub {
          font-size: 13px;
          color: #8B6F5A;
          margin-top: 1px;
          letter-spacing: 0.05em;
        }

        .prayer-chevron {
          color: var(--accent);
          font-size: 16px;
          transition: transform 0.3s ease;
        }

        .prayer-chevron.open { transform: rotate(180deg); }

        .prayer-content {
          max-height: 0;
          overflow: hidden;
          transition: max-height 0.5s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .prayer-content.open { max-height: 600px; }

        .prayer-inner {
          padding: 0 28px 26px;
          border-top: 1px solid rgba(201,168,76,0.15);
        }

        .prayer-text {
          font-family: 'Cormorant Garamond', serif;
          font-size: clamp(17px, 3.5vw, 20px);
          font-style: italic;
          line-height: 1.75;
          color: #2C1810;
          margin-top: 20px;
          font-weight: 400;
        }

        /* Generate button */
        .generate-btn {
          width: 100%;
          display: flex;
          align-items: center;
          justify-content: center;
          gap: 12px;
          padding: 18px;
          background: linear-gradient(135deg, var(--accent), color-mix(in srgb, var(--accent) 70%, #7A5A3A));
          border: none;
          border-radius: 16px;
          cursor: pointer;
          font-family: 'Cormorant Garamond', serif;
          font-size: 20px;
          font-weight: 500;
          color: white;
          letter-spacing: 0.02em;
          box-shadow: 0 4px 20px rgba(0,0,0,0.15);
          transition: all 0.25s ease;
          margin-top: 4px;
        }

        .generate-btn:hover {
          transform: translateY(-2px);
          box-shadow: 0 8px 30px rgba(0,0,0,0.2);
        }

        .generate-btn:active { transform: translateY(0); }

        .generate-btn:disabled {
          opacity: 0.7;
          cursor: not-allowed;
          transform: none;
        }

        /* Skeleton */
        .skeleton-block {
          max-width: 680px;
          margin: 0 auto;
          padding: 0 20px;
        }

        .skeleton {
          background: linear-gradient(90deg, rgba(200,180,160,0.2) 25%, rgba(200,180,160,0.35) 50%, rgba(200,180,160,0.2) 75%);
          background-size: 200% 100%;
          animation: shimmer 1.8s infinite;
          border-radius: 12px;
          margin-bottom: 12px;
        }

        @keyframes shimmer {
          0% { background-position: -200% 0; }
          100% { background-position: 200% 0; }
        }

        .skel-card {
          background: rgba(255,255,255,0.5);
          border-radius: 20px;
          padding: 28px;
          margin-bottom: 16px;
        }

        .skel-line { height: 18px; }
        .skel-line.w100 { width: 100%; }
        .skel-line.w80 { width: 80%; }
        .skel-line.w65 { width: 65%; }
        .skel-line.w50 { width: 50%; }
        .skel-line.h-big { height: 28px; }
        .skel-line.h-sm { height: 14px; }

        /* Daily badge */
        .daily-badge {
          display: inline-flex;
          align-items: center;
          gap: 6px;
          font-size: 11px;
          letter-spacing: 0.15em;
          text-transform: uppercase;
          color: white;
          background: var(--accent);
          padding: 4px 12px;
          border-radius: 20px;
          margin-top: 10px;
          font-family: 'Crimson Pro', serif;
        }

        @media (max-width: 480px) {
          .theme-grid { grid-template-columns: repeat(4, 1fr); gap: 6px; }
          .theme-chip { padding: 8px 4px; }
          .verse-block, .reflection-block, .prayer-block { border-radius: 16px; }
        }
      `}</style>

      <div className="devo-root" style={{ "--accent": accentColor }}>
        {/* Header */}
        <div className="devo-header">
          <div className="devo-ornament">
            <div className="devo-ornament-line" style={{ background: `linear-gradient(90deg, transparent, ${accentColor})` }} />
            <span style={{ color: accentColor, fontSize: 18 }}>✦</span>
            <div className="devo-ornament-line right" style={{ background: `linear-gradient(270deg, transparent, ${accentColor})` }} />
          </div>
          <h1 className="devo-title">Devocional Diario</h1>
          <p className="devo-subtitle">Palabra para el Alma</p>
          <p className="devo-date">{formatDate()}</p>
        </div>

        {/* Theme Selector */}
        <div className="theme-section">
          <button className="theme-toggle" onClick={() => setShowThemes(!showThemes)}>
            <div className="theme-toggle-left">
              <span className="theme-emoji">{selectedTheme.emoji}</span>
              <div>
                <div className="theme-toggle-label">Tema de hoy</div>
                <div className="theme-toggle-name">{selectedTheme.label}</div>
              </div>
            </div>
            <span className={`theme-arrow ${showThemes ? "open" : ""}`}>▾</span>
          </button>

          <div className={`theme-grid ${showThemes ? "open" : ""}`}>
            {THEMES.map((t) => (
              <button
                key={t.id}
                className={`theme-chip ${selectedTheme.id === t.id ? "active" : ""}`}
                style={{ "--chip-color": t.color }}
                onClick={() => handleThemeSelect(t)}
              >
                <span className="theme-chip-emoji">{t.emoji}</span>
                <span className="theme-chip-name">{t.label}</span>
              </button>
            ))}
          </div>
        </div>

        {/* Loading Skeleton */}
        {loading && (
          <div className="skeleton-block">
            <div className="skel-card">
              <div className="skeleton skel-line h-sm w50" style={{ marginBottom: 16 }} />
              <div className="skeleton skel-line h-big w100" style={{ marginBottom: 8 }} />
              <div className="skeleton skel-line h-big w80" style={{ marginBottom: 8 }} />
              <div className="skeleton skel-line h-big w65" style={{ marginBottom: 16 }} />
              <div className="skeleton skel-line h-sm w50" />
            </div>
            <div className="skel-card">
              <div className="skeleton skel-line h-sm w50" style={{ marginBottom: 16 }} />
              {[100, 90, 75, 95, 85, 70].map((w, i) => (
                <div key={i} className={`skeleton skel-line w${w <= 80 ? (w <= 70 ? 65 : 80) : 100}`} style={{ marginBottom: 10 }} />
              ))}
            </div>
            <div className="skel-card">
              <div className="skeleton skel-line h-big w65" />
            </div>
          </div>
        )}

        {/* Devotional Content */}
        {!loading && devotional && !devotional.error && (
          <div className={`devo-card ${fadeIn ? "visible" : ""}`}>

            {/* Verse */}
            <div className="verse-block">
              <div className="verse-label">
                <span className="verse-dot" />
                📖 Versículo del Día
              </div>
              <p className="verse-text">"{devotional.versiculo}"</p>
              <p className="verse-ref">— {devotional.referencia}</p>
            </div>

            {/* Reflection */}
            <div className="reflection-block">
              <div className="reflection-label">
                ❤️ Reflexión
                <div className="refl-line" />
              </div>
              <p className="reflection-p">{devotional.reflexion1}</p>
              <div className="reflection-separator">· · ·</div>
              <p className="reflection-p">{devotional.reflexion2}</p>
              <div className="reflection-separator">· · ·</div>
              <p className="reflection-p">{devotional.reflexion3}</p>
            </div>

            {/* Prayer */}
            <div className="prayer-block">
              <button className="prayer-toggle" onClick={() => setPrayerOpen(!prayerOpen)}>
                <div className="prayer-toggle-left">
                  <span className="prayer-icon">🙏</span>
                  <div>
                    <div className="prayer-toggle-text">Oración Personal</div>
                    <div className="prayer-toggle-sub">
                      {prayerOpen ? "Toca para cerrar" : "Toca para orar"}
                    </div>
                  </div>
                </div>
                <span className={`prayer-chevron ${prayerOpen ? "open" : ""}`}>▾</span>
              </button>
              <div className={`prayer-content ${prayerOpen ? "open" : ""}`}>
                <div className="prayer-inner">
                  <p className="prayer-text">{devotional.oracion}</p>
                </div>
              </div>
            </div>

            {/* Generate New */}
            <button
              className="generate-btn"
              onClick={() => generateDevotional(selectedTheme)}
              disabled={loading}
            >
              <span>✦</span>
              Nuevo devocional sobre {selectedTheme.label}
              <span>✦</span>
            </button>
          </div>
        )}

        {/* Error */}
        {!loading && devotional?.error && (
          <div style={{ maxWidth: 680, margin: "0 auto", padding: "0 20px", textAlign: "center" }}>
            <p style={{ color: "#8B6F5A", fontFamily: "'Crimson Pro', serif", fontSize: 18 }}>
              {devotional.error}
            </p>
            <button
              className="generate-btn"
              style={{ marginTop: 20 }}
              onClick={() => generateDevotional(selectedTheme)}
            >
              Intentar de nuevo
            </button>
          </div>
        )}
      </div>
    </>
  );
}

