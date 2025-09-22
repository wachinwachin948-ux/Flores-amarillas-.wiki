<!doctype html>

<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Flores para ti — Página personalizada</title>
  <style>
    :root{--bg:#fff8f0;--card:#ffffff;--accent:#f6c968;--text:#333}
    html,body{height:100%;margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial}
    body{background:linear-gradient(180deg,#fff 0%,var(--bg) 100%);display:flex;align-items:center;justify-content:center;padding:24px}
    .card{max-width:900px;width:100%;background:var(--card);border-radius:16px;box-shadow:0 10px 30px rgba(0,0,0,0.08);padding:28px;display:grid;grid-template-columns:1fr 360px;gap:20px;align-items:center}
    .left{padding:8px}
    h1{margin:0 0 12px;font-size:28px;color:var(--text)}
    p.lead{margin:0 0 18px;font-size:18px;color:#444}
    .message{background:linear-gradient(90deg, rgba(246,200,104,0.12), rgba(246,200,104,0.04));border-radius:12px;padding:18px;font-size:20px;color:var(--text);line-height:1.3}
    .meta{margin-top:12px;font-size:14px;color:#666}
    .right{display:flex;flex-direction:column;gap:12px;align-items:center}
    .flower{width:320px;height:320px;display:flex;align-items:center;justify-content:center}
    /* Simple stylized flower using SVG colors */
    .controls{display:flex;gap:8px;flex-wrap:wrap}
    .btn{background:var(--accent);border:none;padding:10px 12px;border-radius:10px;cursor:pointer;font-weight:600}
    .btn.secondary{background:#eee}
    input[type="text"]{padding:8px;border-radius:8px;border:1px solid #ddd;width:100%}
    footer{grid-column:1/-1;margin-top:6px;font-size:13px;color:#777}
    @media(max-width:880px){.card{grid-template-columns:1fr;max-width:520px}.flower{width:220px;height:220px}}
  </style>
</head>
<body>
  <div class="card">
    <div class="left">
      <h1>Flores personalizadas</h1>
      <p class="lead">Comparte un mensaje bonito. Puedes usar los parámetros <code>nombre</code> y <code>mensaje</code> en la URL.</p><div class="message" id="messageBox">Cargando mensaje…</div>
  <div class="meta" id="metaText"></div>

  <div style="margin-top:14px;">
    <label style="font-size:13px;color:#555">Editar nombre</label>
    <input id="inputNombre" type="text" placeholder="Ana" />
    <label style="font-size:13px;color:#555;margin-top:8px;display:block">Editar mensaje</label>
    <input id="inputMensaje" type="text" placeholder="Hola Ana, estas flores..." />

    <div class="controls" style="margin-top:10px">
      <button class="btn" id="btnGenerar">Generar link</button>
      <button class="btn secondary" id="btnCopiar">Copiar link</button>
      <button class="btn secondary" id="btnRestablecer">Restablecer</button>
    </div>
  </div>

</div>
<div class="right">
  <div class="flower" aria-hidden="true">
    <!-- Simple decorative SVG flower -->
    <svg viewBox="0 0 200 200" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <radialGradient id="g" cx="50%" cy="40%">
          <stop offset="0%" stop-color="#fff7e6"/>
          <stop offset="100%" stop-color="#fde6b8"/>
        </radialGradient>
      </defs>
      <rect width="100%" height="100%" rx="20" fill="url(#g)" />
      <g transform="translate(100,100)">
        <g id="petals" fill="#FFD966" stroke="#F6C968" stroke-width="2">
          <ellipse rx="16" ry="42" transform="rotate(0) translate(0,-60)"/>
          <ellipse rx="16" ry="42" transform="rotate(45) translate(0,-60)"/>
          <ellipse rx="16" ry="42" transform="rotate(90) translate(0,-60)"/>
          <ellipse rx="16" ry="42" transform="rotate(135) translate(0,-60)"/>
          <ellipse rx="16" ry="42" transform="rotate(180) translate(0,-60)"/>
          <ellipse rx="16" ry="42" transform="rotate(225) translate(0,-60)"/>
          <ellipse rx="16" ry="42" transform="rotate(270) translate(0,-60)"/>
          <ellipse rx="16" ry="42" transform="rotate(315) translate(0,-60)"/>
        </g>
        <circle r="28" fill="#FFD28A" stroke="#F3B04C" stroke-width="3"/>
      </g>
    </svg>
  </div>
  <div style="text-align:center;font-size:14px;color:#555">Vista previa de la tarjeta</div>
</div>

<footer>Instrucciones: abre esta página con <code>?nombre=Ana&mensaje=Tu%20texto%20aquí</code> en la URL.<br>Ejemplo: <code>?nombre=Ana&mensaje=Hola%20Ana%20%21</code></footer>

  </div><script>
  // Helpers
  function getQueryParams(){
    const q = {};
    location.search.replace(/^[?]/,'').split('&').filter(Boolean).forEach(pair=>{
      const [k,v] = pair.split('=');
      try{ q[decodeURIComponent(k)] = v === undefined ? '' : decodeURIComponent(v.replace(/\+/g,' ')); }catch(e){ q[k]=v }
    });
    return q;
  }
  function escapeHtml(s){
    return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
  }

  const params = getQueryParams();
  const nombre = params.nombre || '';
  const mensaje = params.mensaje || '';
  const messageBox = document.getElementById('messageBox');
  const metaText = document.getElementById('metaText');
  const inputNombre = document.getElementById('inputNombre');
  const inputMensaje = document.getElementById('inputMensaje');

  // Fill inputs and preview
  inputNombre.value = nombre;
  inputMensaje.value = mensaje;

  function render(){
    const n = inputNombre.value.trim();
    const m = inputMensaje.value.trim();
    const display = m || (n ? `Hola ${n}, estas flores son para ti 🌼` : 'Hola — escribe un mensaje o añade parámetros en la URL.');
    messageBox.innerHTML = escapeHtml(display);
    metaText.textContent = n ? `Destinatario: ${n}` : 'Sin destinatario';
  }
  render();

  // Buttons
  document.getElementById('btnGenerar').addEventListener('click', ()=>{
    const n = encodeURIComponent(inputNombre.value.trim());
    const m = encodeURIComponent(inputMensaje.value.trim());
    const base = location.origin && location.origin !== 'null' ? location.origin + location.pathname : location.pathname; // works on file:// as pathname
    const url = `${base}?nombre=${n}&mensaje=${m}`;
    // Show generated link in a prompt so user can copy if browser blocks clipboard
    try{
      navigator.clipboard.writeText(url).then(()=> alert('Link generado y copiado al portapapeles:\n'+url));
    }catch(e){ prompt('Link generado (cópialo):', url); }
  });

  document.getElementById('btnCopiar').addEventListener('click', async ()=>{
    const n = encodeURIComponent(inputNombre.value.trim());
    const m = encodeURIComponent(inputMensaje.value.trim());
    const base = location.origin && location.origin !== 'null' ? location.origin + location.pathname : location.pathname;
    const url = `${base}?nombre=${n}&mensaje=${m}`;
    try{
      await navigator.clipboard.writeText(url);
      alert('Link copiado al portapapeles!');
    }catch(e){ prompt('No se pudo copiar automáticamente. Copia manualmente:', url); }
  });

  document.getElementById('btnRestablecer').addEventListener('click', ()=>{
    inputNombre.value = '';
    inputMensaje.value = '';
    render();
  });

  inputNombre.addEventListener('input', render);
  inputMensaje.addEventListener('input', render);
</script></body>
</html>