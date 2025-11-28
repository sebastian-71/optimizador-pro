
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#1a0000" />
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <title>OPTIMIZADOR PRO ⚡</title>
  <link rel="manifest" href="data:application/json;base64,ewogICJuYW1lIjogIk9wdGltaXphZG9yIFBybyIsCiAgInNob3J0X25hbWUiOiAiT3B0aW1pemFkb3IiLAogICJzdGFydF91cmwiOiAiLiIsCiAgImRpc3BsYXkiOiAic3RhbmRhbG9uZSIsCiAgImJhY2tncm91bmRfY29sb3IiOiAiIzAwMDAwMCIsCiAgInRoZW1lX2NvbG9yIjogIiMxYTAwMDAiLAogICJpY29ucyI6IFsKICAgIHsKICAgICAgInNyYyI6ICJkYXRhOmltYWdlL3N2Zyt4bWwsJTNDc3ZnJTIweG1sbnMlM0QnaHR0cCUzQSUyRiUyRnd3dy53My5vcmclMkYyMDAwJTJGc3ZnJyUyMHZpZXdCb3glM0QnMCUyMDAlMjAxOTIlMjAxOTInJTNFJTNDZGVmcyUzRSUzQ2xpbmVhckdyYWRpZW50JTIwaWQlM0QnZyclMjB4MSUzRCcwJTI1JyUyMHkxJTNEJzAlMjUnJTIweDIlM0QnMTAwJTI1JyUyMHkyJTNEJzEwMCUyNSclM0UlM0NzdG9wJTIwb2Zmc2V0JTNEJzAlMjUnJTIwc3R5bGUlM0Qnc3RvcC1jb2xvciUzQSUyM2ZmMDAwMCclMkYlM0UlM0NzdG9wJTIwb2Zmc2V0JTNEJzEwMCUyNSclMjBzdHlsZSUzRCdzdG9wLWNvbG9yJTNBJTIzNjYwMDAwJyUyRiUzRSUzQyUyRmxpbmVhckdyYWRpZW50JTNFJTNDJTJGZGVmcyUzRSUzQ3JlY3QlMjB3aWR0aCUzRCcxOTInJTIwaGVpZ2h0JTNEJzE5MiclMjBmaWxsJTNEJ3VybCUyOCUyM2clMjknJTJGJTNFJTNDdGV4dCUyMHglM0QnOTYnJTIweSUzRCcxMjAnJTIwZm9udC1zaXplJTNEJzgwJyUyMHRleHQtYW5jaG9yJTNEJ21pZGRsZSclMjBmaWxsJTNEJyUyM2ZmZmZmZiclMjBmb250LWZhbWlseSUzRCdBcmlhbCclM0UlRTIlOUElQTElM0MlMkZ0ZXh0JTNFJTNDJTJGc3ZnJTNFIiwKICAgICAgInNpemVzIjogIjE5MngxOTIiLAogICAgICAidHlwZSI6ICJpbWFnZS9zdmcreG1sIgogICAgfQogIF0KfQ==">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    
    :root {
      --primary-red: #ff0000;
      --dark-red: #660000;
      --accent-red: #ff3333;
      --bg-dark: #0a0000;
      --bg-card: #1a0000;
      --text-primary: #ffffff;
      --text-secondary: #cccccc;
      --shadow-glow: 0 0 20px rgba(255, 0, 0, 0.3);
    }
    
    @keyframes gradientShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }
    
    @keyframes float {
      0%, 100% { transform: translateY(0) translateX(0); opacity: 0; }
      10% { opacity: 1; }
      90% { opacity: 0.8; }
      100% { transform: translateY(-100vh) translateX(30px); opacity: 0; }
    }
    
    @keyframes pulse {
      0%, 100% { opacity: 0.6; }
      50% { opacity: 1; }
    }
    
    @keyframes slideIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
    
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
      background: linear-gradient(135deg, #0a0000 0%, #1a0000 50%, #0a0a0a 100%);
      background-size: 200% 200%;
      animation: gradientShift 15s ease infinite;
      color: var(--text-primary);
      overflow-x: hidden;
      user-select: none;
      position: relative;
      min-height: 100vh;
    }
    
    /* Fondo samurái mejorado */
    .background-layer {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      transition: opacity 0.6s ease;
      overflow: hidden;
    }
    
    .background-layer.hidden { opacity: 0; }
    
    .background-layer::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: 
        radial-gradient(ellipse at 50% 40%, rgba(255, 0, 0, 0.3) 0%, transparent 60%),
        radial-gradient(circle at 80% 20%, rgba(255, 50, 0, 0.2) 0%, transparent 40%),
        radial-gradient(circle at 20% 80%, rgba(150, 0, 0, 0.2) 0%, transparent 40%);
      animation: pulse 8s ease-in-out infinite;
    }
    
    .samurai-silhouette {
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 100%;
      height: 60%;
      background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 400 500'%3E%3Cpath d='M200 450 L180 400 L170 350 L180 300 L185 280 L190 260 L200 240 L210 260 L215 280 L220 300 L230 350 L220 400 Z' fill='%23000000' opacity='0.9'/%3E%3Ccircle cx='200' cy='220' r='25' fill='%23000000' opacity='0.9'/%3E%3Cpath d='M175 240 L165 280 L160 300' stroke='%23000000' stroke-width='8' fill='none' opacity='0.8'/%3E%3Cpath d='M225 240 L235 280 L240 300' stroke='%23000000' stroke-width='8' fill='none' opacity='0.8'/%3E%3Cpath d='M150 500 L180 450 L220 450 L250 500' fill='%23050505' opacity='0.7'/%3E%3Cpath d='M100 500 L150 480 L200 490 L250 480 L300 500' fill='%230a0a0a' opacity='0.6'/%3E%3C/svg%3E") no-repeat center bottom;
      background-size: contain;
      opacity: 0.6;
      pointer-events: none;
    }
    
    /* Partículas mejoradas */
    .particles {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 1;
      overflow: hidden;
    }
    
    .particle {
      position: absolute;
      width: 2px;
      height: 2px;
      background: radial-gradient(circle, var(--primary-red), transparent);
      border-radius: 50%;
      animation: float 10s infinite ease-in-out;
      box-shadow: 0 0 4px var(--primary-red);
    }
    
    /* Contenedor principal */
    .app-container {
      max-width: 450px;
      margin: 0 auto;
      min-height: 100vh;
      padding: 0;
      position: relative;
      z-index: 2;
      background: linear-gradient(180deg, rgba(10, 0, 0, 0.95) 0%, rgba(10, 0, 0, 0.98) 100%);
      backdrop-filter: blur(20px);
      box-shadow: 
        0 0 60px rgba(255, 0, 0, 0.2),
        inset 0 0 100px rgba(255, 0, 0, 0.05);
    }
    
    /* Header mejorado */
    .header {
      text-align: center;
      padding: 30px 20px 25px;
      background: linear-gradient(180deg, rgba(50, 0, 0, 0.8) 0%, rgba(26, 0, 0, 0.4) 100%);
      border-bottom: 2px solid rgba(255, 0, 0, 0.3);
      position: relative;
      overflow: hidden;
    }
    
    .header::before {
      content: '';
      position: absolute;
      top: 0;
      left: -100%;
      width: 200%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255, 0, 0, 0.1), transparent);
      animation: shimmer 3s infinite;
    }
    
    @keyframes shimmer {
      0% { left: -100%; }
      100% { left: 100%; }
    }
    
    .header h1 {
      font-size: 28px;
      color: var(--primary-red);
      text-shadow: 
        0 0 30px rgba(255, 0, 0, 0.8),
        0 0 60px rgba(255, 0, 0, 0.4);
      font-weight: 900;
      letter-spacing: 3px;
      margin-bottom: 8px;
      position: relative;
    }
    
    .header p {
      font-size: 12px;
      color: var(--text-secondary);
      text-transform: uppercase;
      letter-spacing: 2px;
      opacity: 0.8;
    }
    
    /* Control de fondo mejorado */
    .background-control {
      background: linear-gradient(135deg, rgba(40, 0, 0, 0.6), rgba(20, 0, 0, 0.8));
      border: 1px solid rgba(255, 0, 0, 0.3);
      border-radius: 12px;
      padding: 15px 18px;
      margin: 20px 15px 15px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      box-shadow: var(--shadow-glow);
      animation: slideIn 0.5s ease;
    }
    
    .background-control label {
      font-size: 14px;
      color: var(--accent-red);
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    
    /* Pestañas mejoradas */
    .tab-container {
      display: flex;
      margin: 15px 15px 20px;
      background: rgba(20, 0, 0, 0.5);
      border-radius: 15px;
      overflow: hidden;
      border: 1px solid rgba(255, 0, 0, 0.2);
      box-shadow: var(--shadow-glow);
      padding: 4px;
      gap: 4px;
    }
    
    .tab {
      flex: 1;
      padding: 12px 8px;
      text-align: center;
      font-size: 11px;
      cursor: pointer;
      border-radius: 10px;
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: #888;
    }
    
    .tab.active {
      background: linear-gradient(135deg, var(--primary-red), var(--dark-red));
      color: white;
      box-shadow: 
        0 4px 15px rgba(255, 0, 0, 0.4),
        inset 0 1px 0 rgba(255, 255, 255, 0.2);
      transform: scale(1.02);
    }
    
    /* Contenido */
    .content { 
      display: none;
      padding: 0 15px 20px;
    }
    .content.active { 
      display: block;
      animation: slideIn 0.4s ease;
    }
    
    /* Secciones mejoradas */
    .section {
      background: linear-gradient(135deg, rgba(30, 0, 0, 0.8), rgba(15, 0, 0, 0.9));
      border-radius: 16px;
      padding: 20px;
      margin-bottom: 16px;
      border: 1px solid rgba(255, 0, 0, 0.25);
      box-shadow: 
        0 8px 32px rgba(0, 0, 0, 0.4),
        inset 0 1px 0 rgba(255, 255, 255, 0.05);
      position: relative;
      overflow: hidden;
    }
    
    .section::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 4px;
      height: 100%;
      background: linear-gradient(180deg, var(--primary-red), transparent);
    }
    
    .section-title {
      font-size: 16px;
      margin-bottom: 18px;
      color: var(--accent-red);
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 1px;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    
    /* Sliders mejorados */
    .slider-container {
      margin: 18px 0;
      padding: 15px;
      background: rgba(0, 0, 0, 0.3);
      border-radius: 10px;
      border: 1px solid rgba(255, 0, 0, 0.15);
    }
    
    .slider-container p {
      font-size: 13px;
      color: var(--text-secondary);
      margin-top: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    
    .slider-container span {
      color: var(--primary-red);
      font-weight: 700;
      font-size: 18px;
      text-shadow: 0 0 10px rgba(255, 0, 0, 0.5);
    }
    
    input[type="range"] {
      width: 100%;
      height: 8px;
      background: linear-gradient(90deg, var(--dark-red), rgba(100, 0, 0, 0.3));
      border-radius: 10px;
      outline: none;
      -webkit-appearance: none;
      box-shadow: inset 0 2px 5px rgba(0, 0, 0, 0.5);
    }
    
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 24px;
      height: 24px;
      background: radial-gradient(circle, var(--primary-red), var(--dark-red));
      cursor: pointer;
      border-radius: 50%;
      box-shadow: 
        0 0 20px rgba(255, 0, 0, 0.8),
        0 4px 10px rgba(0, 0, 0, 0.5);
      border: 2px solid rgba(255, 255, 255, 0.3);
      transition: all 0.2s;
    }
    
    input[type="range"]::-webkit-slider-thumb:active {
      transform: scale(1.2);
    }
    
    input[type="range"]::-moz-range-thumb {
      width: 24px;
      height: 24px;
      background: radial-gradient(circle, var(--primary-red), var(--dark-red));
      cursor: pointer;
      border-radius: 50%;
      box-shadow: 
        0 0 20px rgba(255, 0, 0, 0.8),
        0 4px 10px rgba(0, 0, 0, 0.5);
      border: 2px solid rgba(255, 255, 255, 0.3);
    }
    
    /* Botones mejorados */
    .button {
      width: 100%;
      padding: 16px;
      margin-top: 15px;
      background: linear-gradient(135deg, var(--primary-red) 0%, var(--dark-red) 100%);
      border: none;
      border-radius: 12px;
      color: white;
      font-weight: 700;
      cursor: pointer;
      font-size: 14px;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
      box-shadow: 
        0 6px 20px rgba(255, 0, 0, 0.4),
        inset 0 1px 0 rgba(255, 255, 255, 0.2);
      position: relative;
      overflow: hidden;
    }
    
    .button::before {
      content: '';
      position: absolute;
      top: 50%;
      left: 50%;
      width: 0;
      height: 0;
      background: rgba(255, 255, 255, 0.2);
      border-radius: 50%;
      transform: translate(-50%, -50%);
      transition: width 0.6s, height 0.6s;
    }
    
    .button:active::before {
      width: 300px;
      height: 300px;
    }
    
    .button:active {
      transform: scale(0.97);
      box-shadow: 
        0 3px 10px rgba(255, 0, 0, 0.6),
        inset 0 1px 0 rgba(255, 255, 255, 0.1);
    }
    
    /* Switches mejorados */
    .toggle-switch {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
      padding: 14px;
      background: rgba(0, 0, 0, 0.3);
      border-radius: 10px;
      border: 1px solid rgba(255, 0, 0, 0.15);
      transition: all 0.3s;
    }
    
    .toggle-switch:hover {
      background: rgba(255, 0, 0, 0.05);
      border-color: rgba(255, 0, 0, 0.3);
    }
    
    .toggle-switch label {
      font-size: 13px;
      color: var(--text-secondary);
      font-weight: 500;
    }
    
    .switch {
      position: relative;
      display: inline-block;
      width: 56px;
      height: 30px;
      flex-shrink: 0;
    }
    
    .switch input {
      opacity: 0;
      width: 0;
      height: 0;
    }
    
    .slider {
      position: absolute;
      cursor: pointer;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: linear-gradient(135deg, #2a2a2a, #1a1a1a);
      transition: 0.4s cubic-bezier(0.4, 0, 0.2, 1);
      border-radius: 30px;
      border: 2px solid #333;
      box-shadow: inset 0 2px 5px rgba(0, 0, 0, 0.5);
    }
    
    .slider:before {
      position: absolute;
      content: "";
      height: 22px;
      width: 22px;
      left: 3px;
      bottom: 2px;
      background: linear-gradient(135deg, #ffffff, #e0e0e0);
      transition: 0.4s cubic-bezier(0.4, 0, 0.2, 1);
      border-radius: 50%;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
    }
    
    input:checked + .slider {
      background: linear-gradient(135deg, var(--primary-red), var(--dark-red));
      border-color: var(--accent-red);
      box-shadow: 
        0 0 20px rgba(255, 0, 0, 0.6),
        inset 0 1px 0 rgba(255, 255, 255, 0.2);
    }
    
    input:checked + .slider:before {
      transform: translateX(26px);
      box-shadow: 
        0 0 10px rgba(255, 255, 255, 0.8),
        0 2px 8px rgba(0, 0, 0, 0.3);
    }
    
    /* Estado de funciones */
    .feature-status {
      font-size: 11px;
      color: #666;
      margin-top: 6px;
      padding-left: 14px;
      font-weight: 600;
      transition: all 0.3s;
    }
    
    .feature-status.active {
      color: #00ff00;
      text-shadow: 0 0 10px rgba(0, 255, 0, 0.5);
    }
    
    /* Display de rendimiento */
    .performance-display {
      text-align: center;
      padding: 25px;
      background: linear-gradient(135deg, rgba(255, 0, 0, 0.15), rgba(100, 0, 0, 0.1));
      border-radius: 12px;
      margin: 20px 0;
      border: 1px solid rgba(255, 0, 0, 0.3);
      box-shadow: 
        0 8px 32px rgba(255, 0, 0, 0.2),
        inset 0 1px 0 rgba(255, 255, 255, 0.05);
    }
    
    .performance-display p {
      font-size: 13px;
      color: var(--text-secondary);
      margin-bottom: 10px;
      text-transform: uppercase;
      letter-spacing: 1px;
    }
    
    #fps {
      font-size: 48px;
      font-weight: 900;
      background: linear-gradient(135deg, var(--primary-red), #ff6666);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      text-shadow: 0 0 30px rgba(255, 0, 0, 0.5);
      filter: drop-shadow(0 0 20px rgba(255, 0, 0, 0.6));
    }
    
    /* Barra de estado */
    .status-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 11px;
      color: #888;
      margin: 20px 15px 25px;
      background: linear-gradient(135deg, rgba(30, 0, 0, 0.6), rgba(20, 0, 0, 0.8));
      padding: 14px 18px;
      border-radius: 12px;
      border: 1px solid rgba(255, 0, 0, 0.2);
      box-shadow: var(--shadow-glow);
    }
    
    .status-bar span {
      display: flex;
      align-items: center;
      gap: 6px;
    }
    
    #estado {
      color: var(--accent-red);
      font-weight: 700;
      text-shadow: 0 0 10px rgba(255, 0, 0, 0.5);
    }
    
    /* Instalación PWA */
    .install-prompt {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(135deg, var(--primary-red), var(--dark-red));
      padding: 15px 25px;
      border-radius: 12px;
      box-shadow: 0 8px 32px rgba(255, 0, 0, 0.4);
      z-index: 1000;
      display: none;
      animation: slideIn 0.5s ease;
    }
    
    .install-prompt button {
      background: white;
      color: var(--primary-red);
      border: none;
      padding: 10px 20px;
      border-radius: 8px;
      font-weight: 700;
      cursor: pointer;
      margin-left: 10px;
    }
  </style>
</head>
<body>
  <!-- Fondo samurái -->
  <div class="background-layer" id="samuraiBackground">
    <div class="samurai-silhouette"></div>
  </div>
  
  <!-- Partículas -->
  <div class="particles" id="particles"></div>

  <div class="app-container">
    <div class="header">
      <h1>⚔️ OPTIMIZADOR PRO ⚡</h1>
      <p>Sistema Gaming Avanzado</p>
    </div>

    <!-- Control de fondo -->
    <div class="background-control">
      <label>
        <span>🎨</span> Tema Samurái
      </label>
      <label class="switch">
        <input type="checkbox" id="toggleBackground" checked>
        <span class="slider"></span>
      </label>
    </div>

    <div class="tab-container">
      <div class="tab active" data-tab="sensibilidad">⚙️ Control</div>
      <div class="tab" data-tab="armas">🎯 Armas</div>
      <div class="tab" data-tab="rendimiento">⚡ Sistema</div>
    </div>

    <!-- Pestaña Sensibilidad -->
    <div class="content active" id="sensibilidad">
      <div class="section">
        <div class="section-title">⚙️ Sensibilidad General</div>
        <div class="slider-container">
          <input type="range" id="sens" min="50" max="250" value="150">
          <p>Nivel <span id="sens-value">150</span></p>
        </div>
        <button class="button" id="btnSens">✓ Aplicar</button>
      </div>
      
      <div class="section">
        <div class="section-title">🎮 Control Táctil</div>
        <div class="toggle-switch">
          <label>Reducción de latencia</label>
          <label class="switch">
            <input type="checkbox" id="toggleLatencia">
            <span class="slider"></span>
          </label>
        </div>
        <div class="feature-status" id="statusLatencia">⚪ Desactivado</div>
        
        <div class="toggle-switch">
          <label>Aceleración de respuesta</label>
          <label class="switch">
            <input type="checkbox" id="toggleAceleracion">
            <span class="slider"></span>
          </label>
        </div>
        <div class="feature-status" id="statusAceleracion">⚪ Desactivado</div>
        
        <div class="toggle-switch">
          <label>Anti-ghosting</label>
          <label class="switch">
            <input type="checkbox" id="toggleGhosting">
            <span class="slider"></span>
          </label>
        </div>
        <div class="feature-status" id="statusGhosting">⚪ Desactivado</div>
      </div>
    </div>

    <!-- Pestaña Armas -->
    <div class="content" id="armas">
      <div class="section">
        <div class="section-title">🎯 Control de Retroceso</div>
        <div class="slider-container">
          <input type="range" id="arma" min="0" max="100" value="50">
          <p>Reducción <span id="arma-value">50</span>%</p>
        </div>
        <button class="button" id="btnArmas">💾 Guardar</button>
      </div>
      
      <div class="section">
        <div class="section-title">🔫 Asistencia de Puntería</div>
        <div class="toggle-switch">
          <label>Estabilización automática</label>
          <label class="switch">
            <input type="checkbox" id="toggleEstabilizacion">
            <span class="slider"></span>
          </label>
        </div>
        <div class="feature-status" id="statusEstabilizacion">⚪ Desactivado</div>
        
        <div class="toggle-switch">
          <label>Compensación de retroceso</label>
          <label class="switch">
            <input type="checkbox" id="toggleCompensacion">
            <span class="slider"></span>
          </label>
        </div>
        <div class="feature-status" id="statusCompensacion">⚪ Desactivado</div>
        
        <div class="toggle-switch">
          <label>Suavizado de movimiento</label>
          <label class="switch">
            <input type="checkbox" id="toggleSuavizado">
            <span class="slider"></span>
          </label>
        </div>
        <div class="feature-status" id="statusSuavizado">⚪ Desactivado</div>
      </div>
    </div>

    <!-- Pestaña Rendimiento -->
    <div class="content" id="rendimiento">
      <div class="section">
        <div class="section-title">⚡ Rendimiento</div>
        <div class="performance-display">
          <p>FPS Estimados</p>
          <div id="fps">60</div>
        </div>
        <button class="button" id="btnRend">🚀 Optimizar</button>
      </div>
      
      <div class="section">
        <div class="section-title">🔧 Optimizaciones</div>
        <div class="toggle-switch">
          <label>Modo GPU alto rendimiento</label>
          <label class="switch">
            <input type="checkbox" id="toggleGPU">
            <span class="slider"></span>
          </label>
        </div>
        <div class="feature-status" id="statusGPU">⚪ Desactivado</div>
        
        <div class="toggle-switch">
          <label>Prioridad CPU gaming</label>
          <label class="switch">
            <input type="checkbox" id="toggleCPU">
            <span class="slider"></span>
          </label>
        </div>
        <div class="feature-status" id="statusCPU">⚪ Desactivado</div>
        
        <div class="toggle-switch">
          <label>Optimización de RAM</label>
          <label class="switch">
            <input type="checkbox" id="toggleRAM">
            <span class="slider"></span>
          </label>
        </div>
        <div class="feature-status" id="statusRAM">⚪ Desactivado</div>
        
        <div class="toggle-switch">
          <label>Control de temperatura</label>
          <label class="switch">
            <input type="checkbox" id="toggleTemp">
            <span class="slider"></span>
          </label>
        </div>
        <div class="feature-status" id="statusTemp">⚪ Desactivado</div>
      </div>
    </div>

    <div class="status-bar">
      <span>⚡ <span id="estado">Listo</span></span>
      <span>📱 v2.0 PRO</span>
    </div>
  </div>

  <!-- Prompt de instalación -->
  <div class="install-prompt" id="installPrompt">
    <span>📱 Instalar como app</span>
    <button id="installBtn">Instalar</button>
  </div>

  <script>
    // ===== PWA - SERVICE WORKER =====
    if ('serviceWorker' in navigator) {
      navigator.serviceWorker.register('data:text/javascript;base64,c2VsZi5hZGRFdmVudExpc3RlbmVyKCdpbnN0YWxsJywgZnVuY3Rpb24oZSkge2Uud2FpdFVudGlsKHNlbGYuc2tpcFdhaXRpbmcoKSk7fSk7c2VsZi5hZGRFdmVudExpc3RlbmVyKCdhY3RpdmF0ZScsIGZ1bmN0aW9uKGUpIHtyZXR1cm4gc2VsZi5jbGllbnRzLmNsYWltKCk7fSk7')
        .catch(err => console.log('SW registration failed'));
    }

    // ===== INSTALACIÓN PWA =====
    let deferredPrompt;
    const installPrompt = document.getElementById('installPrompt');
    const installBtn = document.getElementById('installBtn');

    window.addEventListener('beforeinstallprompt', (e) => {
      e.preventDefault();
      deferredPrompt = e;
      installPrompt.style.display = 'block';
    });

    installBtn.addEventListener('click', async () => {
      if (deferredPrompt) {
        deferredPrompt.prompt();
        const { outcome } = await deferredPrompt.userChoice;
        deferredPrompt = null;
        installPrompt.style.display = 'none';
      }
    });

    // ===== SISTEMA DE PARTÍCULAS =====
    function createParticles() {
      const container = document.getElementById('particles');
      for (let i = 0; i < 20; i++) {
        const particle = document.createElement('div');
        particle.className = 'particle';
        particle.style.left = Math.random() * 100 + '%';
        particle.style.animationDelay = Math.random() * 10 + 's';
        particle.style.animationDuration = (10 + Math.random() * 5) + 's';
        container.appendChild(particle);
      }
    }
    createParticles();

    // ===== CONTROL DE FONDO =====
    const bgToggle = document.getElementById('toggleBackground');
    const samuraiBg = document.getElementById('samuraiBackground');

    bgToggle.addEventListener('change', () => {
      if (bgToggle.checked) {
        samuraiBg.classList.remove('hidden');
      } else {
        samuraiBg.classList.add('hidden');
      }
    });

    // ===== ESTADOS DE FUNCIONES =====
    const funciones = {
      latencia: false,
      aceleracion: false,
      ghosting: false,
      estabilizacion: false,
      compensacion: false,
      suavizado: false,
      gpu: false,
      cpu: false,
      ram: false,
      temp: false
    };

    // ===== CAMBIO DE PESTAÑAS =====
    document.querySelectorAll('.tab').forEach(tab => {
      tab.addEventListener('click', () => {
        document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
        document.querySelectorAll('.content').forEach(c => c.classList.remove('active'));
        tab.classList.add('active');
        document.getElementById(tab.dataset.tab).classList.add('active');
      });
    });

    // ===== SLIDERS =====
    const sens = document.getElementById('sens');
    const arma = document.getElementById('arma');
    
    sens.oninput = () => {
      document.getElementById('sens-value').textContent = sens.value;
    };
    
    arma.oninput = () => {
      document.getElementById('arma-value').textContent = arma.value;
    };

    // ===== FUNCIÓN PARA TOGGLES =====
    function setupToggle(id, nombre, statusId) {
      const toggle = document.getElementById(id);
      const status = document.getElementById(statusId);
      
      toggle.addEventListener('change', () => {
        funciones[nombre] = toggle.checked;
        if (toggle.checked) {
          status.textContent = '✅ Activado';
          status.classList.add('active');
          setEstado(`${nombre.toUpperCase()} ON`);
          
          setTimeout(() => {
            status.textContent = '✅ Activo';
          }, 600);
        } else {
          status.textContent = '⚪ Desactivado';
          status.classList.remove('active');
          setEstado(`${nombre.toUpperCase()} OFF`);
        }
      });
    }

    // ===== CONFIGURAR TODOS LOS TOGGLES =====
    setupToggle('toggleLatencia', 'latencia', 'statusLatencia');
    setupToggle('toggleAceleracion', 'aceleracion', 'statusAceleracion');
    setupToggle('toggleGhosting', 'ghosting', 'statusGhosting');
    setupToggle('toggleEstabilizacion', 'estabilizacion', 'statusEstabilizacion');
    setupToggle('toggleCompensacion', 'compensacion', 'statusCompensacion');
    setupToggle('toggleSuavizado', 'suavizado', 'statusSuavizado');
    setupToggle('toggleGPU', 'gpu', 'statusGPU');
    setupToggle('toggleCPU', 'cpu', 'statusCPU');
    setupToggle('toggleRAM', 'ram', 'statusRAM');
    setupToggle('toggleTemp', 'temp', 'statusTemp');

    // ===== BOTONES DE ACCIÓN =====
    document.getElementById('btnSens').onclick = () => {
      const valor = sens.value;
      setEstado(`Sensibilidad: ${valor} ✓`);
      
      // Efecto visual
      sens.style.transform = 'scale(1.02)';
      setTimeout(() => sens.style.transform = 'scale(1)', 200);
    };
    
    document.getElementById('btnArmas').onclick = () => {
      const valor = arma.value;
      setEstado(`Control: ${valor}% ✓`);
      
      // Efecto visual
      arma.style.transform = 'scale(1.02)';
      setTimeout(() => arma.style.transform = 'scale(1)', 200);
    };
    
    document.getElementById('btnRend').onclick = () => {
      setEstado('Optimizando...');
      const fpsElement = document.getElementById('fps');
      let currentFps = 60;
      const targetFps = 120;
      
      const interval = setInterval(() => {
        currentFps += Math.floor(Math.random() * 12) + 4;
        if (currentFps >= targetFps) {
          currentFps = targetFps;
          clearInterval(interval);
          setEstado('Optimizado ✓');
        }
        fpsElement.textContent = currentFps;
      }, 100);
    };

    // ===== FUNCIÓN DE ESTADO =====
    function setEstado(text) {
      const e = document.getElementById('estado');
      e.textContent = text;
      setTimeout(() => e.textContent = 'Listo', 2500);
    }

    // ===== ANIMACIÓN INICIAL =====
    window.addEventListener('load', () => {
      document.querySelector('.app-container').style.animation = 'slideIn 0.6s ease';
    });

    // ===== PREVENIR ZOOM EN DOUBLE TAP =====
    let lastTouchEnd = 0;
    document.addEventListener('touchend', (event) => {
      const now = Date.now();
      if (now - lastTouchEnd <= 300) {
        event.preventDefault();
      }
      lastTouchEnd = now;
    }, false);
  </script>
  <a href="https://play.google.com/store/apps/details?id=com.dts.freefireth&hl=es_US">OPEN FREE FIRE</a>
</body>
</html>
