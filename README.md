<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Control de Mantenimiento — Geotécnica</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0F0F0F;
  --surface: #1A1A1A;
  --surface2: #222222;
  --border: #2E2E2E;
  --border-light: #3A3A3A;
  --text: #F0EDE8;
  --text-muted: #888;
  --text-faint: #555;
  --accent: #E8C547;
  --accent-dim: rgba(232,197,71,0.12);
  --accent-border: rgba(232,197,71,0.3);
  --critico: #FF4444;
  --critico-dim: rgba(255,68,68,0.1);
  --urgente: #FF8C00;
  --urgente-dim: rgba(255,140,0,0.1);
  --normal: #4A9EFF;
  --normal-dim: rgba(74,158,255,0.1);
  --preventivo: #44CC88;
  --preventivo-dim: rgba(68,204,136,0.1);
  --resuelto: #555;
  --resuelto-dim: rgba(85,85,85,0.15);
  --radius: 12px;
  --radius-sm: 7px;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body { font-family: 'DM Sans', sans-serif; background: var(--bg); color: var(--text); min-height: 100vh; font-size: 14px; }

/* SCROLLBAR */
::-webkit-scrollbar { width: 4px; height: 4px; }
::-webkit-scrollbar-track { background: var(--bg); }
::-webkit-scrollbar-thumb { background: var(--border-light); border-radius: 4px; }

/* TOP BAR */
.topbar { background: var(--surface); border-bottom: 1px solid var(--border); height: 56px; display: flex; align-items: center; justify-content: space-between; padding: 0 1.5rem; position: sticky; top: 0; z-index: 100; }
.topbar-logo { display: flex; align-items: center; gap: 10px; }
.logo-mark { width: 32px; height: 32px; background: var(--accent); border-radius: 7px; display: flex; align-items: center; justify-content: center; }
.logo-mark svg { width: 18px; height: 18px; }
.logo-text { font-family: 'Syne', sans-serif; font-size: 15px; font-weight: 700; letter-spacing: -0.3px; }
.logo-sub { font-size: 11px; color: var(--text-muted); margin-left: 2px; }
.topbar-right { display: flex; align-items: center; gap: 10px; }
.admin-pill { background: var(--accent-dim); border: 1px solid var(--accent-border); color: var(--accent); border-radius: 20px; padding: 5px 14px; font-size: 12px; font-weight: 500; cursor: pointer; display: flex; align-items: center; gap: 6px; font-family: 'DM Mono', monospace; transition: all 0.15s; }
.admin-pill:hover { background: var(--accent); color: #000; }
.admin-logout { background: none; border: none; color: var(--text-muted); cursor: pointer; font-size: 14px; padding: 0 0 0 4px; }

/* NAV */
.nav { background: var(--surface); border-bottom: 1px solid var(--border); display: flex; padding: 0 1.5rem; overflow-x: auto; gap: 0; }
.nav::-webkit-scrollbar { display: none; }
.nav-item { padding: 12px 16px; font-size: 13px; font-weight: 500; color: var(--text-muted); cursor: pointer; border-bottom: 2px solid transparent; white-space: nowrap; transition: all 0.15s; display: flex; align-items: center; gap: 6px; }
.nav-item.active { color: var(--accent); border-bottom-color: var(--accent); }
.nav-item:hover:not(.active) { color: var(--text); }
.nav-badge { background: var(--critico); color: white; border-radius: 10px; padding: 1px 6px; font-size: 10px; font-weight: 700; }

/* MAIN */
.main { max-width: 1100px; margin: 0 auto; padding: 1.5rem; }
.section { display: none; } .section.active { display: block; }

/* OVERLAYS */
.overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.7); z-index: 300; display: flex; align-items: center; justify-content: center; padding: 1rem; backdrop-filter: blur(4px); }
.overlay.hidden { display: none; }
.modal { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 1.75rem; width: 100%; max-width: 520px; max-height: 90vh; overflow-y: auto; }
.modal-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.25rem; }
.modal-header h2 { font-family: 'Syne', sans-serif; font-size: 18px; font-weight: 700; }
.modal-close { background: none; border: none; color: var(--text-muted); cursor: pointer; font-size: 20px; padding: 2px 6px; line-height: 1; }
.modal-close:hover { color: var(--text); }

/* PIN */
.pin-row { display: flex; gap: 10px; justify-content: center; margin: 1.25rem 0; }
.pin-digit { width: 54px; height: 62px; font-size: 26px; font-weight: 700; text-align: center; border: 1.5px solid var(--border); border-radius: var(--radius-sm); font-family: 'DM Mono', monospace; background: var(--surface2); color: var(--text); outline: none; transition: border-color 0.12s; }
.pin-digit:focus { border-color: var(--accent); }
.pin-error { color: var(--critico); font-size: 13px; text-align: center; margin-top: -8px; display: none; }

/* FORMS */
.fg { display: flex; flex-direction: column; gap: 6px; margin-bottom: 14px; }
.fg label { font-size: 12px; font-weight: 500; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.4px; }
.fg input, .fg select, .fg textarea {
  font-family: 'DM Sans', sans-serif; font-size: 14px;
  border: 1px solid var(--border); border-radius: var(--radius-sm);
  padding: 10px 13px; background: var(--surface2); color: var(--text);
  outline: none; transition: border-color 0.12s; width: 100%;
}
.fg input:focus, .fg select:focus, .fg textarea:focus { border-color: var(--accent); }
.fg textarea { resize: vertical; min-height: 80px; }
.fg select option { background: var(--surface2); }
.grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.grid3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 14px; }

/* URGENCY SELECTOR */
.urgency-grid { display: grid; grid-template-columns: repeat(4,1fr); gap: 8px; margin-bottom: 14px; }
.urg-btn { border: 1.5px solid var(--border); border-radius: var(--radius-sm); padding: 10px 6px; text-align: center; cursor: pointer; background: var(--surface2); transition: all 0.12s; }
.urg-btn .urg-dot { width: 10px; height: 10px; border-radius: 50%; margin: 0 auto 5px; }
.urg-btn .urg-lbl { font-size: 11px; font-weight: 600; color: var(--text-muted); }
.urg-btn.sel-critico   { border-color: var(--critico);    background: var(--critico-dim); }
.urg-btn.sel-urgente   { border-color: var(--urgente);    background: var(--urgente-dim); }
.urg-btn.sel-normal    { border-color: var(--normal);     background: var(--normal-dim); }
.urg-btn.sel-preventivo{ border-color: var(--preventivo); background: var(--preventivo-dim); }
.urg-btn.sel-critico .urg-lbl   { color: var(--critico); }
.urg-btn.sel-urgente .urg-lbl   { color: var(--urgente); }
.urg-btn.sel-normal .urg-lbl    { color: var(--normal); }
.urg-btn.sel-preventivo .urg-lbl{ color: var(--preventivo); }

/* STATUS BADGE */
.badge { display: inline-flex; align-items: center; gap: 5px; font-size: 11px; font-weight: 700; padding: 3px 10px; border-radius: 20px; font-family: 'DM Mono', monospace; text-transform: uppercase; letter-spacing: 0.3px; white-space: nowrap; }
.badge-critico    { background: var(--critico-dim);    color: var(--critico);    border: 1px solid rgba(255,68,68,0.25); }
.badge-urgente    { background: var(--urgente-dim);    color: var(--urgente);    border: 1px solid rgba(255,140,0,0.25); }
.badge-normal     { background: var(--normal-dim);     color: var(--normal);     border: 1px solid rgba(74,158,255,0.25); }
.badge-preventivo { background: var(--preventivo-dim); color: var(--preventivo); border: 1px solid rgba(68,204,136,0.25); }
.badge-resuelto   { background: var(--resuelto-dim);   color: var(--resuelto);   border: 1px solid #333; }

/* BUTTONS */
.btn-primary { width: 100%; padding: 12px; background: var(--accent); color: #000; border: none; border-radius: var(--radius-sm); font-family: 'Syne', sans-serif; font-size: 14px; font-weight: 700; cursor: pointer; transition: all 0.15s; }
.btn-primary:hover { background: #F5D460; }
.btn-sm { padding: 6px 14px; background: var(--surface2); border: 1px solid var(--border); border-radius: var(--radius-sm); font-family: 'DM Sans', sans-serif; font-size: 12px; font-weight: 500; cursor: pointer; color: var(--text-muted); transition: all 0.12s; white-space: nowrap; }
.btn-sm:hover { border-color: var(--border-light); color: var(--text); }
.btn-sm.accent { color: var(--accent); border-color: var(--accent-border); background: var(--accent-dim); }
.btn-sm.danger { color: var(--critico); border-color: rgba(255,68,68,0.3); }
.btn-sm.success { color: var(--preventivo); border-color: rgba(68,204,136,0.3); }

/* DASHBOARD STATS */
.stats-grid { display: grid; grid-template-columns: repeat(4,1fr); gap: 12px; margin-bottom: 1.5rem; }
.stat-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 1.1rem 1.25rem; }
.stat-num { font-family: 'Syne', sans-serif; font-size: 28px; font-weight: 800; line-height: 1; }
.stat-lbl { font-size: 11px; color: var(--text-muted); margin-top: 6px; text-transform: uppercase; letter-spacing: 0.5px; }
.stat-card.critico { border-color: rgba(255,68,68,0.2); }
.stat-card.critico .stat-num { color: var(--critico); }
.stat-card.urgente { border-color: rgba(255,140,0,0.2); }
.stat-card.urgente .stat-num { color: var(--urgente); }

/* VEHICLE CARDS */
.vehicles-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 14px; }
.vehicle-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; cursor: pointer; transition: all 0.15s; position: relative; }
.vehicle-card:hover { border-color: var(--border-light); transform: translateY(-2px); }
.vehicle-card.has-critico { border-color: rgba(255,68,68,0.3); }
.vehicle-card.has-urgente:not(.has-critico) { border-color: rgba(255,140,0,0.25); }
.vc-header { padding: 1rem 1.25rem 0.75rem; display: flex; justify-content: space-between; align-items: flex-start; }
.vc-name { font-family: 'Syne', sans-serif; font-size: 16px; font-weight: 700; }
.vc-plate { font-family: 'DM Mono', monospace; font-size: 12px; color: var(--text-muted); margin-top: 2px; }
.vc-body { padding: 0 1.25rem 0.75rem; }
.vc-issues { display: flex; flex-wrap: wrap; gap: 5px; margin-bottom: 8px; }
.vc-meta { font-size: 12px; color: var(--text-faint); }
.vc-footer { padding: 0.6rem 1.25rem; border-top: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; background: rgba(255,255,255,0.02); }
.vc-km { font-family: 'DM Mono', monospace; font-size: 12px; color: var(--text-muted); }
.vc-fuel { font-size: 12px; }

/* PRIORITY LIST */
.priority-list { display: flex; flex-direction: column; gap: 10px; }
.issue-row { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 1rem 1.25rem; display: flex; gap: 14px; align-items: flex-start; transition: all 0.12s; }
.issue-row:hover { border-color: var(--border-light); }
.issue-row.critico { border-left: 3px solid var(--critico); }
.issue-row.urgente  { border-left: 3px solid var(--urgente); }
.issue-row.normal   { border-left: 3px solid var(--normal); }
.issue-row.preventivo { border-left: 3px solid var(--preventivo); }
.issue-left { flex: 1; min-width: 0; }
.issue-vehicle { font-family: 'Syne', sans-serif; font-size: 13px; font-weight: 700; margin-bottom: 3px; }
.issue-plate { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--text-muted); }
.issue-desc { font-size: 13px; color: var(--text-muted); margin-top: 5px; line-height: 1.4; }
.issue-right { flex-shrink: 0; display: flex; flex-direction: column; align-items: flex-end; gap: 6px; }
.issue-date { font-size: 11px; color: var(--text-faint); font-family: 'DM Mono', monospace; }

/* VEHICLE DETAIL */
.detail-header { display: flex; align-items: flex-start; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 12px; }
.detail-title { font-family: 'Syne', sans-serif; font-size: 26px; font-weight: 800; }
.detail-sub { font-family: 'DM Mono', monospace; font-size: 13px; color: var(--text-muted); margin-top: 4px; }
.detail-actions { display: flex; gap: 8px; flex-wrap: wrap; }
.detail-tabs { display: flex; gap: 3px; background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 3px; margin-bottom: 1.25rem; width: fit-content; }
.dtab { padding: 7px 16px; font-size: 13px; cursor: pointer; border-radius: 5px; border: none; background: transparent; color: var(--text-muted); font-family: 'DM Sans', sans-serif; transition: all 0.12s; font-weight: 500; }
.dtab.active { background: var(--surface2); color: var(--text); border: 1px solid var(--border); }

/* ISSUE CARD in detail */
.issue-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); margin-bottom: 12px; overflow: hidden; }
.ic-header { padding: 1rem 1.25rem 0.75rem; display: flex; justify-content: space-between; align-items: flex-start; gap: 10px; }
.ic-title { font-weight: 600; font-size: 14px; flex: 1; }
.ic-actions { display: flex; gap: 6px; flex-shrink: 0; }
.ic-body { padding: 0 1.25rem 1rem; }
.ic-desc { font-size: 13px; color: var(--text-muted); line-height: 1.5; margin-bottom: 8px; }
.ic-meta { font-size: 12px; color: var(--text-faint); font-family: 'DM Mono', monospace; }

/* QUOTES */
.quote-row { display: flex; gap: 10px; align-items: center; padding: 8px 0; border-bottom: 1px solid var(--border); }
.quote-row:last-child { border-bottom: none; }
.quote-part { flex: 1; font-size: 13px; }
.quote-price { font-family: 'DM Mono', monospace; font-size: 13px; color: var(--accent); font-weight: 500; white-space: nowrap; }
.quote-status { font-size: 11px; padding: 2px 8px; border-radius: 10px; font-weight: 600; white-space: nowrap; }
.qs-pendiente  { background: rgba(255,140,0,0.1); color: var(--urgente); }
.qs-aprobado   { background: var(--preventivo-dim); color: var(--preventivo); }
.qs-comprado   { background: var(--normal-dim); color: var(--normal); }
.qs-instalado  { background: var(--resuelto-dim); color: #888; }
.quote-total { display: flex; justify-content: flex-end; padding: 10px 0 0; font-family: 'DM Mono', monospace; font-size: 14px; font-weight: 500; color: var(--accent); }

/* EMPTY */
.empty { text-align: center; padding: 3rem 1rem; color: var(--text-faint); }
.empty .eico { font-size: 36px; margin-bottom: 12px; }
.empty p { font-size: 14px; }

/* TOAST */
.toast { position: fixed; bottom: 1.5rem; left: 50%; transform: translateX(-50%); background: var(--surface); border: 1px solid var(--border); color: var(--text); padding: 10px 20px; border-radius: 20px; font-size: 13px; font-weight: 500; box-shadow: 0 8px 30px rgba(0,0,0,0.5); transition: opacity 0.3s; opacity: 0; pointer-events: none; white-space: nowrap; z-index: 999; }
.toast.show { opacity: 1; }

/* SYNC BANNER */
.sync-banner { display: none; background: var(--accent); color: #000; text-align: center; padding: 7px; font-size: 12px; font-weight: 600; }

/* MAINTENANCE & REVISION ALERTS */
.alert-bar { display: flex; align-items: center; gap: 10px; padding: 10px 14px; border-radius: var(--radius-sm); font-size: 13px; font-weight: 500; margin-bottom: 8px; }
.alert-bar.critico  { background: var(--critico-dim);   border: 1px solid rgba(255,68,68,0.3);  color: var(--critico); }
.alert-bar.urgente  { background: var(--urgente-dim);   border: 1px solid rgba(255,140,0,0.3);  color: var(--urgente); }
.alert-bar.ok       { background: var(--preventivo-dim);border: 1px solid rgba(68,204,136,0.3); color: var(--preventivo); }
.km-progress-wrap { margin: 8px 0; }
.km-progress-label { display: flex; justify-content: space-between; font-size: 11px; color: var(--text-muted); margin-bottom: 4px; font-family: 'DM Mono', monospace; }
.km-progress-bar { height: 6px; background: var(--border); border-radius: 3px; overflow: hidden; }
.km-progress-fill { height: 100%; border-radius: 3px; transition: width 0.4s; }
.rev-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 1rem 1.25rem; margin-bottom: 10px; display: flex; align-items: flex-start; gap: 14px; }
.rev-card.vencida  { border-color: rgba(255,68,68,0.4);  background: var(--critico-dim); }
.rev-card.proxima  { border-color: rgba(255,140,0,0.4);  background: var(--urgente-dim); }
.rev-card.vigente  { border-color: rgba(68,204,136,0.3); }
.rev-icon { font-size: 24px; flex-shrink: 0; margin-top: 2px; }
.rev-info { flex: 1; }
.rev-title { font-weight: 600; font-size: 14px; margin-bottom: 2px; }
.rev-vehicle { font-size: 12px; color: var(--text-muted); font-family: 'DM Mono', monospace; }
.rev-date { font-size: 13px; margin-top: 4px; }
.rev-days { font-size: 11px; margin-top: 2px; }
.mant-log { background: var(--surface2); border-radius: var(--radius-sm); padding: 8px 12px; margin-bottom: 6px; display: flex; justify-content: space-between; align-items: center; font-size: 13px; }
.mant-log-left { flex: 1; }
.mant-log-date { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--text-muted); }
.mant-log-km   { font-family: 'DM Mono', monospace; font-size: 12px; color: var(--accent); }

/* RESPONSIVE */
@media (max-width: 600px) {
  .stats-grid { grid-template-columns: 1fr 1fr; }
  .vehicles-grid { grid-template-columns: 1fr; }
  .grid2 { grid-template-columns: 1fr; }
  .grid3 { grid-template-columns: 1fr 1fr; }
  .urgency-grid { grid-template-columns: 1fr 1fr; }
}
</style>
</head>
<body>

<!-- ADD MAINTENANCE MODAL -->
<div class="overlay hidden" id="overlay-mant">
  <div class="modal">
    <div class="modal-header">
      <h2 id="mant-modal-title">Registrar mantenimiento</h2>
      <button class="modal-close" onclick="closeModal('overlay-mant')">✕</button>
    </div>
    <div class="fg"><label>Vehículo</label>
      <select id="m-vehiculo"><option value="">Seleccionar vehículo...</option></select>
    </div>
    <div class="fg"><label>Tipo de mantenimiento</label>
      <select id="m-tipo">
        <option value="Aceite y filtros">Aceite y filtros</option>
        <option value="Frenos">Frenos</option>
        <option value="Llantas">Llantas</option>
        <option value="Transmisión">Transmisión</option>
        <option value="Motor">Motor</option>
        <option value="Eléctrico">Eléctrico</option>
        <option value="Suspensión">Suspensión</option>
        <option value="Enfriamiento">Enfriamiento</option>
        <option value="Preventivo general">Preventivo general</option>
        <option value="Otro">Otro</option>
      </select>
    </div>
    <div class="grid2">
      <div class="fg"><label>Km al momento del servicio</label><input type="number" id="m-km-actual" placeholder="0"></div>
      <div class="fg"><label>Próximo servicio (km)</label><input type="number" id="m-km-proximo" placeholder="0"></div>
    </div>
    <div class="grid2">
      <div class="fg"><label>Fecha del servicio</label><input type="date" id="m-fecha"></div>
      <div class="fg"><label>Costo (L)</label><input type="number" id="m-costo" placeholder="0.00" step="0.01"></div>
    </div>
    <div class="fg"><label>Taller / Mecánico</label><input type="text" id="m-taller" placeholder="Ej: Taller Hernández..."></div>
    <div class="fg" style="margin-bottom:1.25rem"><label>Observaciones</label>
      <textarea id="m-obs" placeholder="Detalles del servicio realizado..."></textarea>
    </div>
    <input type="hidden" id="m-edit-id">
    <button class="btn-primary" onclick="saveMant()">Guardar mantenimiento</button>
  </div>
</div>

<!-- ADD REVISION MODAL -->
<div class="overlay hidden" id="overlay-rev">
  <div class="modal">
    <div class="modal-header">
      <h2 id="rev-modal-title">Registrar revisión</h2>
      <button class="modal-close" onclick="closeModal('overlay-rev')">✕</button>
    </div>
    <div class="fg"><label>Vehículo</label>
      <select id="r-vehiculo"><option value="">Seleccionar vehículo...</option></select>
    </div>
    <div class="fg"><label>Tipo de revisión / documento</label>
      <select id="r-tipo">
        <option value="Revisión técnica">Revisión técnica</option>
        <option value="SOAT / Seguro">SOAT / Seguro</option>
        <option value="Circulación / Matrícula">Circulación / Matrícula</option>
        <option value="Inspección de frenos">Inspección de frenos</option>
        <option value="Revisión de gases">Revisión de gases</option>
        <option value="Licencia de operación">Licencia de operación</option>
        <option value="Otro">Otro</option>
      </select>
    </div>
    <div class="grid2">
      <div class="fg"><label>Fecha de emisión</label><input type="date" id="r-fecha-emision"></div>
      <div class="fg"><label>Fecha de vencimiento</label><input type="date" id="r-fecha-vence"></div>
    </div>
    <div class="fg"><label>No. de documento / referencia</label>
      <input type="text" id="r-numero" placeholder="Ej: 2024-00123">
    </div>
    <div class="fg" style="margin-bottom:1.25rem"><label>Notas</label>
      <textarea id="r-notas" placeholder="Observaciones, lugar de revisión..."></textarea>
    </div>
    <input type="hidden" id="r-edit-id">
    <button class="btn-primary" onclick="saveRev()">Guardar revisión</button>
  </div>
</div>

<!-- PIN MODAL -->
<div class="overlay hidden" id="overlay-pin">
  <div class="modal" style="max-width:340px;text-align:center">
    <div style="font-size:36px;margin-bottom:8px">🔐</div>
    <h2 style="font-family:'Syne',sans-serif;font-weight:800;margin-bottom:6px">Admin</h2>
    <p style="color:var(--text-muted);font-size:14px;margin-bottom:0">Ingresa tu PIN para editar</p>
    <div class="pin-row">
      <input class="pin-digit" type="password" maxlength="1" id="pin1" inputmode="numeric" oninput="pinNext(this,'pin2')">
      <input class="pin-digit" type="password" maxlength="1" id="pin2" inputmode="numeric" oninput="pinNext(this,'pin3')" onkeydown="pinBack(event,this,'pin1')">
      <input class="pin-digit" type="password" maxlength="1" id="pin3" inputmode="numeric" oninput="pinNext(this,'pin4')" onkeydown="pinBack(event,this,'pin2')">
      <input class="pin-digit" type="password" maxlength="1" id="pin4" inputmode="numeric" oninput="checkPin()" onkeydown="pinBack(event,this,'pin3')">
    </div>
    <div class="pin-error" id="pin-error">PIN incorrecto</div>
    <button class="btn-sm" onclick="closeModal('overlay-pin')" style="margin:8px auto 0">Cancelar</button>
  </div>
</div>

<!-- ADD ISSUE MODAL -->
<div class="overlay hidden" id="overlay-issue">
  <div class="modal">
    <div class="modal-header">
      <h2 id="issue-modal-title">Nuevo diagnóstico</h2>
      <button class="modal-close" onclick="closeModal('overlay-issue')">✕</button>
    </div>
    <div class="fg"><label>Vehículo</label>
      <select id="i-vehiculo"><option value="">Seleccionar vehículo...</option></select>
    </div>
    <div class="fg"><label>Título del problema</label>
      <input type="text" id="i-titulo" placeholder="Ej: Frenos desgastados, fuga de aceite...">
    </div>
    <div class="fg"><label>Urgencia</label></div>
    <div class="urgency-grid">
      <div class="urg-btn" onclick="setUrg('Crítico')"   id="u-critico">   <div class="urg-dot" style="background:var(--critico)"></div>   <div class="urg-lbl">Crítico</div></div>
      <div class="urg-btn" onclick="setUrg('Urgente')"   id="u-urgente">   <div class="urg-dot" style="background:var(--urgente)"></div>   <div class="urg-lbl">Urgente</div></div>
      <div class="urg-btn" onclick="setUrg('Normal')"    id="u-normal">    <div class="urg-dot" style="background:var(--normal)"></div>    <div class="urg-lbl">Normal</div></div>
      <div class="urg-btn" onclick="setUrg('Preventivo')" id="u-preventivo"><div class="urg-dot" style="background:var(--preventivo)"></div><div class="urg-lbl">Preventivo</div></div>
    </div>
    <div class="fg"><label>Descripción / Diagnóstico</label>
      <textarea id="i-desc" placeholder="Detalla el problema, síntomas, observaciones..."></textarea>
    </div>
    <div class="grid2">
      <div class="fg"><label>Km actuales</label><input type="number" id="i-km" placeholder="0"></div>
      <div class="fg"><label>Fecha detección</label><input type="date" id="i-fecha"></div>
    </div>
    <div class="fg" style="margin-bottom:1.25rem"><label>Taller / Responsable</label>
      <input type="text" id="i-taller" placeholder="Ej: Taller Hernández, Mecánico propio...">
    </div>
    <input type="hidden" id="i-edit-id">
    <button class="btn-primary" onclick="saveIssue()">Guardar diagnóstico</button>
  </div>
</div>

<!-- ADD QUOTE MODAL -->
<div class="overlay hidden" id="overlay-quote">
  <div class="modal">
    <div class="modal-header">
      <h2>Agregar cotización</h2>
      <button class="modal-close" onclick="closeModal('overlay-quote')">✕</button>
    </div>
    <div class="fg"><label>Pieza / Repuesto / Trabajo</label>
      <input type="text" id="q-parte" placeholder="Ej: Pastillas de freno delanteras, mano de obra...">
    </div>
    <div class="grid2">
      <div class="fg"><label>Precio (L)</label><input type="number" id="q-precio" placeholder="0.00" step="0.01"></div>
      <div class="fg"><label>Estado</label>
        <select id="q-status">
          <option value="Pendiente">Pendiente</option>
          <option value="Aprobado">Aprobado</option>
          <option value="Comprado">Comprado</option>
          <option value="Instalado">Instalado</option>
        </select>
      </div>
    </div>
    <div class="fg" style="margin-bottom:1.25rem"><label>Proveedor / Notas</label>
      <input type="text" id="q-proveedor" placeholder="Ej: Refaccionaria Norte, Amazon...">
    </div>
    <input type="hidden" id="q-issue-id">
    <button class="btn-primary" onclick="saveQuote()">Agregar cotización</button>
  </div>
</div>

<!-- ADD VEHICLE MODAL -->
<div class="overlay hidden" id="overlay-vehicle">
  <div class="modal">
    <div class="modal-header">
      <h2 id="veh-modal-title">Agregar vehículo</h2>
      <button class="modal-close" onclick="closeModal('overlay-vehicle')">✕</button>
    </div>
    <div class="grid2">
      <div class="fg"><label>Nombre / Modelo</label><input type="text" id="v-nombre" placeholder="Ej: Pathfinder, K2700..."></div>
      <div class="fg"><label>Placa</label><input type="text" id="v-placa" placeholder="Ej: HAP5237"></div>
    </div>
    <div class="grid3">
      <div class="fg"><label>Año</label><input type="number" id="v-anio" placeholder="2020"></div>
      <div class="fg"><label>Tipo</label>
        <select id="v-tipo">
          <option>Camioneta</option><option>Camión</option><option>Pickup</option>
          <option>Panel / Furgón</option><option>Cisterna</option><option>Low Boy</option><option>Otro</option>
        </select>
      </div>
      <div class="fg"><label>Color</label><input type="text" id="v-color" placeholder="Blanco"></div>
    </div>
    <div class="grid2">
      <div class="fg"><label>Km actuales</label><input type="number" id="v-km" placeholder="0"></div>
      <div class="fg"><label>Próx. mantenimiento (km)</label><input type="number" id="v-km-next" placeholder="0"></div>
    </div>
    <div class="fg" style="margin-bottom:1.25rem"><label>Observaciones iniciales</label>
      <textarea id="v-obs" placeholder="Estado general, pendientes conocidos..."></textarea>
    </div>
    <input type="hidden" id="v-edit-id">
    <button class="btn-primary" onclick="saveVehicle()">Guardar vehículo</button>
  </div>
</div>

<!-- SYNC BANNER -->
<div class="sync-banner" id="sync-banner">🔄 Sincronizando con Google Sheets...</div>

<!-- TOP BAR -->
<div class="topbar">
  <div class="topbar-logo">
    <div class="logo-mark">
      <svg viewBox="0 0 24 24" fill="black"><path d="M19 9l-7-7-7 7v11a1 1 0 001 1h4v-5h4v5h4a1 1 0 001-1V9z"/></svg>
    </div>
    <div>
      <div class="logo-text">Mantenimiento<span class="logo-sub"> · Geotécnica</span></div>
    </div>
  </div>
  <div class="topbar-right">
    <div id="admin-badge" style="display:none;align-items:center;gap:6px;background:var(--accent-dim);border:1px solid var(--accent-border);border-radius:20px;padding:5px 12px;font-size:12px;color:var(--accent);font-weight:600">
      ⚙️ Admin <button class="admin-logout" onclick="logoutAdmin()">✕</button>
    </div>
    <div class="admin-pill" onclick="showPinModal()" id="admin-pill">🔐 Admin</div>
  </div>
</div>

<!-- NAV -->
<div class="nav">
  <div class="nav-item active" onclick="goTo('dashboard')" id="nav-dashboard">📊 Panel</div>
  <div class="nav-item" onclick="goTo('vehiculos')" id="nav-vehiculos">🚗 Vehículos</div>
  <div class="nav-item" onclick="goTo('prioridades')" id="nav-prioridades">⚠️ Prioridades <span class="nav-badge" id="critico-badge" style="display:none">0</span></div>
  <div class="nav-item" onclick="goTo('mantenimientos')" id="nav-mantenimientos">🔧 Mantenimientos <span class="nav-badge" id="mant-badge" style="display:none;background:var(--urgente)">!</span></div>
  <div class="nav-item" onclick="goTo('revisiones')" id="nav-revisiones">📋 Revisiones <span class="nav-badge" id="rev-badge" style="display:none">!</span></div>
  <div class="nav-item admin-nav" onclick="goTo('configuracion')" id="nav-configuracion" style="display:none">⚙️ Config</div>
</div>

<div class="main">

  <!-- DASHBOARD -->
  <div class="section active" id="sec-dashboard">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1.25rem;flex-wrap:wrap;gap:10px">
      <div>
        <h1 style="font-family:'Syne',sans-serif;font-size:22px;font-weight:800">Panel de Flota</h1>
        <p style="font-size:13px;color:var(--text-muted);margin-top:3px">Estado general de todos los vehículos</p>
      </div>
      <div style="display:flex;gap:8px;flex-wrap:wrap" id="admin-actions" style="display:none">
        <button class="btn-sm accent" onclick="openAddVehicle()">+ Vehículo</button>
        <button class="btn-sm accent" onclick="openAddIssue()">+ Diagnóstico</button>
      </div>
    </div>

    <div class="stats-grid" id="stats-grid"></div>

    <h2 style="font-family:'Syne',sans-serif;font-size:15px;font-weight:700;margin-bottom:1rem;color:var(--text-muted);text-transform:uppercase;letter-spacing:0.5px">Vehículos — Vista rápida</h2>
    <div class="vehicles-grid" id="dashboard-vehicles"></div>
  </div>

  <!-- VEHÍCULOS -->
  <div class="section" id="sec-vehiculos">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1.25rem;flex-wrap:wrap;gap:10px">
      <h1 style="font-family:'Syne',sans-serif;font-size:22px;font-weight:800">Vehículos</h1>
      <div style="display:flex;gap:8px" id="veh-admin-actions"></div>
    </div>
    <div class="vehicles-grid" id="vehicles-list"></div>
  </div>

  <!-- PRIORIDADES -->
  <div class="section" id="sec-prioridades">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1.25rem;flex-wrap:wrap;gap:10px">
      <h1 style="font-family:'Syne',sans-serif;font-size:22px;font-weight:800">Prioridades</h1>
      <div style="display:flex;gap:8px;flex-wrap:wrap">
        <select id="filt-urg" onchange="renderPriorities()" style="font-family:'DM Sans',sans-serif;font-size:13px;border:1px solid var(--border);border-radius:var(--radius-sm);padding:7px 12px;background:var(--surface2);color:var(--text);outline:none">
          <option value="">Todas las urgencias</option>
          <option value="Crítico">Crítico</option>
          <option value="Urgente">Urgente</option>
          <option value="Normal">Normal</option>
          <option value="Preventivo">Preventivo</option>
        </select>
        <select id="filt-status" onchange="renderPriorities()" style="font-family:'DM Sans',sans-serif;font-size:13px;border:1px solid var(--border);border-radius:var(--radius-sm);padding:7px 12px;background:var(--surface2);color:var(--text);outline:none">
          <option value="activo">Solo activos</option>
          <option value="">Todos</option>
          <option value="Resuelto">Resueltos</option>
        </select>
      </div>
    </div>
    <div class="priority-list" id="priority-list"></div>
  </div>

  <!-- MANTENIMIENTOS -->
  <div class="section" id="sec-mantenimientos">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1.25rem;flex-wrap:wrap;gap:10px">
      <div>
        <h1 style="font-family:'Syne',sans-serif;font-size:22px;font-weight:800">Mantenimientos</h1>
        <p style="font-size:13px;color:var(--text-muted);margin-top:3px">Registro de servicios y alertas por kilometraje</p>
      </div>
      <div id="mant-admin-btns"></div>
    </div>
    <div id="mant-alerts" style="margin-bottom:1.25rem"></div>
    <div id="mant-list"></div>
  </div>

  <!-- REVISIONES -->
  <div class="section" id="sec-revisiones">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1.25rem;flex-wrap:wrap;gap:10px">
      <div>
        <h1 style="font-family:'Syne',sans-serif;font-size:22px;font-weight:800">Revisiones Vehiculares</h1>
        <p style="font-size:13px;color:var(--text-muted);margin-top:3px">Control de vencimientos y documentos</p>
      </div>
      <div id="rev-admin-btns"></div>
    </div>
    <div id="rev-alerts" style="margin-bottom:1.25rem"></div>
    <div id="rev-list"></div>
  </div>

  <!-- VEHICLE DETAIL -->
  <div class="section" id="sec-detail">
    <div style="margin-bottom:1rem">
      <button class="btn-sm" onclick="goTo('vehiculos')" style="margin-bottom:1rem">← Volver</button>
    </div>
    <div id="detail-content"></div>
  </div>

  <!-- CONFIG -->
  <div class="section" id="sec-configuracion">
    <h1 style="font-family:'Syne',sans-serif;font-size:22px;font-weight:800;margin-bottom:1.25rem">Configuración</h1>
    <div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:1.25rem;margin-bottom:14px">
      <div style="font-size:12px;font-weight:600;text-transform:uppercase;letter-spacing:0.5px;color:var(--text-muted);margin-bottom:1rem">Google Sheets</div>
      <div class="fg"><label>URL del Google Apps Script</label><input type="text" id="cfg-script" placeholder="https://script.google.com/macros/s/.../exec" oninput="saveConfig()"></div>
      <div class="fg" style="margin-bottom:0"><label>URL del Google Sheet</label><input type="text" id="cfg-sheet" placeholder="https://docs.google.com/spreadsheets/d/..." oninput="saveConfig()"></div>
    </div>
    <div style="display:flex;gap:10px;flex-wrap:wrap;margin-bottom:1.25rem">
      <button class="btn-sm accent" onclick="syncAll()" style="padding:9px 16px;font-size:13px">🔄 Sincronizar ahora</button>
      <button class="btn-sm" onclick="exportCSV()" style="padding:9px 16px;font-size:13px">⬇️ Exportar CSV</button>
    </div>
    <div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:1.25rem">
      <div style="font-size:12px;font-weight:600;text-transform:uppercase;letter-spacing:0.5px;color:var(--text-muted);margin-bottom:12px">Zona de peligro</div>
      <button class="btn-sm danger" onclick="clearAll()" style="padding:9px 16px;font-size:13px">🗑️ Borrar datos locales</button>
    </div>
  </div>

</div>
<div class="toast" id="toast"></div>

<script>
// ── CONFIG ────────────────────────────────────────────
const ADMIN_PIN  = '8901';
const DEFAULT_SCRIPT = 'https://script.google.com/macros/s/AKfycbzm6dP6E0azPXi84P15f8CIyW2w2ngzKDVjIwoiqPNDy6v6fGD6D0iV_LkQKrz5aFju/exec';
const DEFAULT_SHEET  = 'https://docs.google.com/spreadsheets/d/1tZiAT8Xtfomgzu8nqAa5FK8InXxSsjvlQHZxXHIslsU/edit';

// ── STATE ─────────────────────────────────────────────
const S = {
  vehicles: [], issues: [], quotes: [],
  maintenances: [],  // { id, vehicleId, tipo, kmActual, kmProximo, fecha, costo, taller, obs }
  revisions: [],     // { id, vehicleId, tipo, fechaEmision, fechaVence, numero, notas }
  isAdmin: false,
  scriptUrl: '', sheetUrl: '',
  currentVehicleId: null,
  editingIssueUrg: ''
};

// ── INITIAL DATA (from your spreadsheet) ─────────────
const INITIAL_VEHICLES = [
  { id:'v1',  name:'Pathfinder',           plate:'HAP5237', year:2013, type:'Camioneta',    color:'',      km:2493665, kmNext:0,    obs:'Pito no sirve, revisar frenos y balanceo, alineamiento, revisar tijeras, empaques, balineras' },
  { id:'v2',  name:'K2700 Gemelo 1',       plate:'HAU6470', year:0,    type:'Camión',       color:'',      km:0,       kmNext:0,    obs:'No tiene km para siguiente mantenimiento pero se tiene que hacer. Sin batería.' },
  { id:'v3',  name:'K2700 Gemelo 2',       plate:'HAU6471', year:2020, type:'Camión',       color:'Amarillo', km:139388, kmNext:0,  obs:'Mala tijera lado conductor, espejo retrovisor quebrado, frenos.' },
  { id:'v4',  name:'ISUZU',                plate:'JAP8287', year:0,    type:'Camión',       color:'',      km:0,       kmNext:0,    obs:'Alineamiento hecho, buenas condiciones' },
  { id:'v5',  name:'H-100',                plate:'HAS6969', year:0,    type:'Panel / Furgón',color:'Rojo', km:190805,  kmNext:0,    obs:'Mantenimiento al día, no se ha reportado problemas' },
  { id:'v6',  name:'HD-45',                plate:'HAP3778', year:0,    type:'Camión',       color:'',      km:175158,  kmNext:0,    obs:'Mantenimiento hecho al día, presenta problemas con la batería' },
  { id:'v7',  name:'L200',                 plate:'VTAO937', year:2022, type:'Pickup',       color:'Verde', km:93119,   kmNext:0,    obs:'Llantas nuevas, alineamiento y balanceo hecho. Check engine pendiente, bote de agua de parabrisas, tiene alógenas nuevas' },
  { id:'v8',  name:'K2700 Doble Cabina',   plate:'HAU6471', year:2020, type:'Camión',       color:'Rojo',  km:164355,  kmNext:0,    obs:'Engrasado, según reporte de conductores se siente bien, igual sería bueno revisar' },
  { id:'v9',  name:'MIXER (Mack)',         plate:'HDA5248', year:0,    type:'Camión',       color:'',      km:0,       kmNext:0,    obs:'Baterías del mixer las estamos usando en el low boy, llantas malas según reporte de Dennis, limpiar por dentro' },
  { id:'v10', name:'Hyundai 65',           plate:'HAD1777', year:2019, type:'Camión',       color:'Amarillo', km:180595, kmNext:0,  obs:'Mantenimiento hecho, regular frenos' },
  { id:'v11', name:'PITSS Low Boy (Kenworth)', plate:'TRC8147', year:0, type:'Low Boy',    color:'',      km:0,       kmNext:0,    obs:'800 hrs · próx 1600 hrs. Ocupa tres baterías de cabezal con tornillo' },
  { id:'v12', name:'Hyundai Tucson (Gerson)', plate:'',    year:0,    type:'Camioneta',    color:'Azul',  km:0,       kmNext:0,    obs:'Mantenimiento al día, no se ha reportado problemas' },
];

const INITIAL_ISSUES = [
  { id:'i1',  vehicleId:'v1',  title:'Pito no funciona',                     urgency:'Normal',     desc:'El pito no sirve, necesita revisión',                       status:'Activo',   fecha:today(), taller:'', km:2493665 },
  { id:'i2',  vehicleId:'v1',  title:'Frenos, balanceo y alineamiento',      urgency:'Urgente',    desc:'Revisar frenos y balanceo, alineamiento, tijeras, empaques, balineras', status:'Activo', fecha:today(), taller:'', km:2493665 },
  { id:'i3',  vehicleId:'v2',  title:'Problemas de batería',                  urgency:'Crítico',    desc:'No tiene batería. Problemas de batería, no se ha movido en dos meses.',  status:'Activo', fecha:today(), taller:'', km:0 },
  { id:'i4',  vehicleId:'v2',  title:'Empaque de válvula, coolant, flecha',  urgency:'Urgente',    desc:'Empaque de válvula roto, coolant, flecha rota.',             status:'Activo',   fecha:today(), taller:'', km:0 },
  { id:'i5',  vehicleId:'v3',  title:'Tijera lado conductor',                urgency:'Urgente',    desc:'Mala tijera lado del conductor.',                            status:'Activo',   fecha:today(), taller:'', km:139388 },
  { id:'i6',  vehicleId:'v3',  title:'Espejo retrovisor quebrado',           urgency:'Normal',     desc:'Espejo retrovisor quebrado.',                                status:'Activo',   fecha:today(), taller:'', km:139388 },
  { id:'i7',  vehicleId:'v3',  title:'Frenos',                               urgency:'Urgente',    desc:'Revisión de frenos pendiente.',                              status:'Activo',   fecha:today(), taller:'', km:139388 },
  { id:'i8',  vehicleId:'v6',  title:'Problema con batería',                 urgency:'Normal',     desc:'Presenta problemas con la batería.',                         status:'Activo',   fecha:today(), taller:'', km:175158 },
  { id:'i9',  vehicleId:'v7',  title:'Check engine pendiente',               urgency:'Urgente',    desc:'Luz de check engine encendida, pendiente diagnóstico.',      status:'Activo',   fecha:today(), taller:'', km:93119 },
  { id:'i10', vehicleId:'v7',  title:'Bote de agua de parabrisas',           urgency:'Normal',     desc:'Bote de agua del parabrisas dañado.',                        status:'Activo',   fecha:today(), taller:'', km:93119 },
  { id:'i11', vehicleId:'v9',  title:'Llantas malas',                        urgency:'Crítico',    desc:'Llantas malas según reporte de Dennis.',                     status:'Activo',   fecha:today(), taller:'', km:0 },
  { id:'i12', vehicleId:'v9',  title:'Limpieza interior',                    urgency:'Normal',     desc:'Limpiar por dentro.',                                        status:'Activo',   fecha:today(), taller:'', km:0 },
  { id:'i13', vehicleId:'v10', title:'Frenos regulares',                     urgency:'Normal',     desc:'Frenos en condición regular, revisar.',                      status:'Activo',   fecha:today(), taller:'', km:180595 },
  { id:'i14', vehicleId:'v11', title:'Tres baterías de cabezal con tornillo','urgency':'Urgente',  desc:'Ocupa tres baterías de cabezal con tornillo.',               status:'Activo',   fecha:today(), taller:'', km:0 },
];

function today() { return new Date().toISOString().slice(0,10); }
function uid()   { return Date.now().toString(36) + Math.random().toString(36).slice(2,6); }
function initials(n) { return (n||'?').trim().split(' ').slice(0,2).map(w=>w[0]||'').join('').toUpperCase(); }

// ── INIT ─────────────────────────────────────────────
function init() {
  S.scriptUrl = localStorage.getItem('mant_script') || DEFAULT_SCRIPT;
  S.sheetUrl  = localStorage.getItem('mant_sheet')  || DEFAULT_SHEET;
  if (!localStorage.getItem('mant_script')) localStorage.setItem('mant_script', DEFAULT_SCRIPT);
  if (!localStorage.getItem('mant_sheet'))  localStorage.setItem('mant_sheet',  DEFAULT_SHEET);

  const cfgScript = document.getElementById('cfg-script');
  const cfgSheet  = document.getElementById('cfg-sheet');
  if (cfgScript) cfgScript.value = S.scriptUrl;
  if (cfgSheet)  cfgSheet.value  = S.sheetUrl;

  // Load from localStorage or seed initial data
  try { S.vehicles     = JSON.parse(localStorage.getItem('mant_vehicles')     || 'null') || []; } catch(e) { S.vehicles = []; }
  try { S.issues       = JSON.parse(localStorage.getItem('mant_issues')       || 'null') || []; } catch(e) { S.issues = []; }
  try { S.quotes       = JSON.parse(localStorage.getItem('mant_quotes')       || 'null') || []; } catch(e) { S.quotes = []; }
  try { S.maintenances = JSON.parse(localStorage.getItem('mant_maintenances') || 'null') || []; } catch(e) { S.maintenances = []; }
  try { S.revisions    = JSON.parse(localStorage.getItem('mant_revisions')    || 'null') || []; } catch(e) { S.revisions = []; }

  if (S.vehicles.length === 0) { S.vehicles = INITIAL_VEHICLES; S.issues = INITIAL_ISSUES; persist(); }

  S.isAdmin = sessionStorage.getItem('mant_admin') === '1';
  applyRole();
  renderDashboard();
  populateVehicleSelect();

  // Sync from Sheets in background
  if (S.sheetUrl) setTimeout(() => syncAll(true), 300);
}

function persist() {
  localStorage.setItem('mant_vehicles',     JSON.stringify(S.vehicles));
  localStorage.setItem('mant_issues',       JSON.stringify(S.issues));
  localStorage.setItem('mant_quotes',       JSON.stringify(S.quotes));
  localStorage.setItem('mant_maintenances', JSON.stringify(S.maintenances));
  localStorage.setItem('mant_revisions',    JSON.stringify(S.revisions));
}

function saveConfig() {
  S.scriptUrl = document.getElementById('cfg-script').value;
  S.sheetUrl  = document.getElementById('cfg-sheet').value;
  localStorage.setItem('mant_script', S.scriptUrl);
  localStorage.setItem('mant_sheet',  S.sheetUrl);
}

// ── ROLE ─────────────────────────────────────────────
function applyRole() {
  const a = S.isAdmin;
  document.getElementById('admin-pill').style.display  = a ? 'none' : 'flex';
  document.getElementById('admin-badge').style.display = a ? 'flex' : 'none';
  document.querySelectorAll('.admin-nav').forEach(el => el.style.display = a ? '' : 'none');
  const aa = document.getElementById('admin-actions');
  if (aa) aa.style.display = a ? 'flex' : 'none';
  const va = document.getElementById('veh-admin-actions');
  if (va) va.innerHTML = a ? '<button class="btn-sm accent" onclick="openAddVehicle()">+ Vehículo</button>' : '';
  const ma = document.getElementById('mant-admin-btns');
  if (ma) ma.innerHTML = a ? '<button class="btn-sm accent" onclick="openAddMant()">+ Registrar mantenimiento</button>' : '';
  const ra = document.getElementById('rev-admin-btns');
  if (ra) ra.innerHTML = a ? '<button class="btn-sm accent" onclick="openAddRev()">+ Agregar revisión</button>' : '';
}

// ── PIN ───────────────────────────────────────────────
function showPinModal() {
  ['pin1','pin2','pin3','pin4'].forEach(id => document.getElementById(id).value = '');
  document.getElementById('pin-error').style.display = 'none';
  document.getElementById('overlay-pin').classList.remove('hidden');
  setTimeout(() => document.getElementById('pin1').focus(), 100);
}
function pinNext(el, nid) { if (el.value.length === 1) document.getElementById(nid).focus(); }
function pinBack(e, el, pid) { if (e.key === 'Backspace' && !el.value) document.getElementById(pid).focus(); }
function checkPin() {
  const pin = ['pin1','pin2','pin3','pin4'].map(id => document.getElementById(id).value).join('');
  if (pin.length < 4) return;
  if (pin === ADMIN_PIN) {
    S.isAdmin = true; sessionStorage.setItem('mant_admin','1');
    closeModal('overlay-pin'); applyRole(); renderDashboard();
    toast('✅ Bienvenido, administrador');
  } else {
    document.getElementById('pin-error').style.display = 'block';
    ['pin1','pin2','pin3','pin4'].forEach(id => document.getElementById(id).value = '');
    document.getElementById('pin1').focus();
  }
}
function logoutAdmin() {
  S.isAdmin = false; sessionStorage.removeItem('mant_admin');
  applyRole(); toast('Sesión cerrada');
}
function closeModal(id) { document.getElementById(id).classList.add('hidden'); }

// ── NAV ───────────────────────────────────────────────
function goTo(sec) {
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  document.getElementById('sec-'+sec).classList.add('active');
  const nav = document.getElementById('nav-'+sec);
  if (nav) nav.classList.add('active');
  if (sec === 'vehiculos')      renderVehicles();
  if (sec === 'prioridades')    renderPriorities();
  if (sec === 'dashboard')      renderDashboard();
  if (sec === 'mantenimientos') renderMantenimientos();
  if (sec === 'revisiones')     renderRevisiones();
}

// ── DASHBOARD ─────────────────────────────────────────
function renderDashboard() {
  const active   = S.issues.filter(i => i.status !== 'Resuelto');
  const criticos = active.filter(i => i.urgency === 'Crítico').length;
  const urgentes = active.filter(i => i.urgency === 'Urgente').length;

  // Nav badge
  const badge = document.getElementById('critico-badge');
  badge.textContent = criticos;
  badge.style.display = criticos > 0 ? 'inline' : 'none';

  document.getElementById('stats-grid').innerHTML = `
    <div class="stat-card critico"><div class="stat-num">${criticos}</div><div class="stat-lbl">🔴 Críticos</div></div>
    <div class="stat-card urgente"><div class="stat-num">${urgentes}</div><div class="stat-lbl">🟠 Urgentes</div></div>
    <div class="stat-card"><div class="stat-num" style="color:var(--normal)">${active.filter(i=>i.urgency==='Normal').length}</div><div class="stat-lbl">🔵 Normales</div></div>
    <div class="stat-card"><div class="stat-num" style="color:var(--preventivo)">${active.filter(i=>i.urgency==='Preventivo').length}</div><div class="stat-lbl">🟢 Preventivos</div></div>
  `;

  const grid = document.getElementById('dashboard-vehicles');
  grid.innerHTML = S.vehicles.map(v => vehicleCardHTML(v, true)).join('');

  // Show admin actions
  const aa = document.getElementById('admin-actions');
  if (aa) aa.style.display = S.isAdmin ? 'flex' : 'none';

  // Update maintenance & revision badges
  updateNavBadges();
}

function updateNavBadges() {
  // Maintenance: vehicles where kmActual >= kmProximo - 1000
  const mantAlerts = getMantAlerts();
  const mb = document.getElementById('mant-badge');
  mb.textContent = mantAlerts.length;
  mb.style.display = mantAlerts.length > 0 ? 'inline' : 'none';

  // Revisions: expired or within 30 days
  const revAlerts = getRevAlerts();
  const rb = document.getElementById('rev-badge');
  rb.textContent = revAlerts.length;
  rb.style.display = revAlerts.length > 0 ? 'inline' : 'none';
}

// Returns latest maintenance per vehicle
function getLatestMant(vehicleId) {
  return S.maintenances
    .filter(m => m.vehicleId === vehicleId)
    .sort((a,b) => Number(b.kmActual)-Number(a.kmActual))[0] || null;
}

function getMantAlerts() {
  // For each vehicle that has a next km set, check if current km is near
  const alerts = [];
  S.vehicles.forEach(v => {
    const latest = getLatestMant(v.id);
    if (!latest || !latest.kmProximo) return;
    const kmActual   = Number(v.km) || 0;
    const kmProximo  = Number(latest.kmProximo);
    const diff = kmProximo - kmActual;
    if (diff <= 1000) alerts.push({ vehicle: v, latest, diff });
  });
  return alerts;
}

function getRevAlerts() {
  const today = new Date(); today.setHours(0,0,0,0);
  const alerts = [];
  S.revisions.forEach(r => {
    if (!r.fechaVence) return;
    const vence = new Date(r.fechaVence); vence.setHours(0,0,0,0);
    const diff = Math.round((vence - today) / (1000*60*60*24));
    if (diff <= 30) {
      const v = S.vehicles.find(x => x.id === r.vehicleId);
      alerts.push({ rev: r, vehicle: v, daysLeft: diff });
    }
  });
  return alerts.sort((a,b) => a.daysLeft - b.daysLeft);
}

function vehicleCardHTML(v, clickable = true) {
  const vIssues  = S.issues.filter(i => i.vehicleId === v.id && i.status !== 'Resuelto');
  const hasCrit  = vIssues.some(i => i.urgency === 'Crítico');
  const hasUrg   = vIssues.some(i => i.urgency === 'Urgente');
  const fuelLvl  = S.issues.filter(i => i.vehicleId === v.id).slice(-1)[0];
  const cls = hasCrit ? 'has-critico' : hasUrg ? 'has-urgente' : '';
  const badges = [...new Set(vIssues.map(i => i.urgency))].map(u => `<span class="badge badge-${u.toLowerCase()}">${u}</span>`).join('');
  const onclick = clickable ? `onclick="openVehicleDetail('${v.id}')"` : '';
  return `<div class="vehicle-card ${cls}" ${onclick}>
    <div class="vc-header">
      <div>
        <div class="vc-name">${v.name}</div>
        <div class="vc-plate">${v.plate||'Sin placa'} ${v.year ? '· '+v.year : ''}</div>
      </div>
      <div style="font-size:22px">${typeIcon(v.type)}</div>
    </div>
    <div class="vc-body">
      <div class="vc-issues">${badges || '<span style="font-size:12px;color:var(--text-faint)">Sin problemas activos</span>'}</div>
      ${vIssues.length ? `<div class="vc-meta">${vIssues.length} problema${vIssues.length!==1?'s':''} activo${vIssues.length!==1?'s':''}</div>` : ''}
    </div>
    <div class="vc-footer">
      <div class="vc-km">${v.km ? v.km.toLocaleString()+' km' : 'Sin km'}</div>
      <div class="vc-fuel" style="font-size:12px;color:var(--text-faint)">${v.type}</div>
    </div>
  </div>`;
}

function typeIcon(type) {
  const m = {'Camioneta':'🚙','Camión':'🚛','Pickup':'🛻','Panel / Furgón':'🚐','Cisterna':'🚒','Low Boy':'🚜','Otro':'🚗'};
  return m[type] || '🚗';
}

// ── VEHICLES LIST ─────────────────────────────────────
function renderVehicles() {
  document.getElementById('vehicles-list').innerHTML = S.vehicles.map(v => vehicleCardHTML(v)).join('');
  const va = document.getElementById('veh-admin-actions');
  if (va) va.innerHTML = S.isAdmin ? '<button class="btn-sm accent" onclick="openAddVehicle()">+ Vehículo</button>' : '';
}

function populateVehicleSelect() {
  const sel = document.getElementById('i-vehiculo');
  while (sel.options.length > 1) sel.remove(1);
  S.vehicles.forEach(v => sel.add(new Option(`${v.name} (${v.plate||'sin placa'})`, v.id)));
}

// ── VEHICLE DETAIL ────────────────────────────────────
function openVehicleDetail(vid) {
  S.currentVehicleId = vid;
  const v = S.vehicles.find(x => x.id === vid);
  if (!v) return;
  renderDetail(v);
  goTo('detail');
  document.getElementById('nav-detail') && document.getElementById('nav-detail').classList.add('active');
}

function renderDetail(v, activeTab = 'diagnosticos') {
  const vIssues = S.issues.filter(i => i.vehicleId === v.id);
  const active  = vIssues.filter(i => i.status !== 'Resuelto');
  const resolved = vIssues.filter(i => i.status === 'Resuelto');
  const allQuotes = S.quotes.filter(q => vIssues.some(i => i.id === q.issueId));
  const totalQuote = allQuotes.reduce((a,q) => a + (Number(q.precio)||0), 0);

  const adminBtns = S.isAdmin ? `
    <button class="btn-sm accent" onclick="openAddIssue('${v.id}')">+ Diagnóstico</button>
    <button class="btn-sm" onclick="openEditVehicle('${v.id}')">✏️ Editar</button>` : '';

  document.getElementById('detail-content').innerHTML = `
    <div class="detail-header">
      <div>
        <div class="detail-title">${typeIcon(v.type)} ${v.name}</div>
        <div class="detail-sub">${v.plate||'Sin placa'} ${v.year?'· '+v.year:''} · ${v.type} ${v.km?'· '+v.km.toLocaleString()+' km':''}</div>
      </div>
      <div class="detail-actions">${adminBtns}</div>
    </div>

    ${v.obs ? `<div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:1rem 1.25rem;margin-bottom:1.25rem;font-size:13px;color:var(--text-muted);line-height:1.5">
      <span style="font-size:11px;font-weight:600;text-transform:uppercase;letter-spacing:0.4px;color:var(--text-faint);display:block;margin-bottom:4px">Observaciones generales</span>
      ${v.obs}
    </div>` : ''}

    <div style="display:flex;gap:12px;margin-bottom:1.25rem;flex-wrap:wrap">
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--radius-sm);padding:10px 16px;text-align:center">
        <div style="font-family:'Syne',sans-serif;font-size:20px;font-weight:800;color:var(--critico)">${active.filter(i=>i.urgency==='Crítico').length}</div>
        <div style="font-size:11px;color:var(--text-muted)">Críticos</div>
      </div>
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--radius-sm);padding:10px 16px;text-align:center">
        <div style="font-family:'Syne',sans-serif;font-size:20px;font-weight:800;color:var(--urgente)">${active.filter(i=>i.urgency==='Urgente').length}</div>
        <div style="font-size:11px;color:var(--text-muted)">Urgentes</div>
      </div>
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--radius-sm);padding:10px 16px;text-align:center">
        <div style="font-family:'Syne',sans-serif;font-size:20px;font-weight:800;color:var(--accent)">L ${totalQuote.toLocaleString(undefined,{minimumFractionDigits:2})}</div>
        <div style="font-size:11px;color:var(--text-muted)">En cotizaciones</div>
      </div>
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--radius-sm);padding:10px 16px;text-align:center">
        <div style="font-family:'Syne',sans-serif;font-size:20px;font-weight:800;color:var(--preventivo)">${resolved.length}</div>
        <div style="font-size:11px;color:var(--text-muted)">Resueltos</div>
      </div>
    </div>

    <div class="detail-tabs">
      <button class="dtab ${activeTab==='diagnosticos'?'active':''}" onclick="switchDetailTab('${v.id}','diagnosticos')">Diagnósticos (${active.length})</button>
      <button class="dtab ${activeTab==='cotizaciones'?'active':''}" onclick="switchDetailTab('${v.id}','cotizaciones')">Cotizaciones (${allQuotes.length})</button>
      <button class="dtab ${activeTab==='historial'?'active':''}" onclick="switchDetailTab('${v.id}','historial')">Historial (${resolved.length})</button>
    </div>

    <div id="detail-tab-content">
      ${activeTab==='diagnosticos' ? renderDiagnosticos(v.id, active) : ''}
      ${activeTab==='cotizaciones' ? renderCotizaciones(v.id) : ''}
      ${activeTab==='historial'    ? renderHistorial(v.id, resolved) : ''}
    </div>
  `;
}

function switchDetailTab(vid, tab) {
  const v = S.vehicles.find(x => x.id === vid);
  if (v) renderDetail(v, tab);
}

function renderDiagnosticos(vid, issues) {
  if (!issues.length) return '<div class="empty"><div class="eico">✅</div><p>Sin problemas activos</p></div>';
  const order = { 'Crítico':0,'Urgente':1,'Normal':2,'Preventivo':3 };
  return issues.sort((a,b) => (order[a.urgency]||9)-(order[b.urgency]||9)).map(iss => {
    const qs = S.quotes.filter(q => q.issueId === iss.id);
    const total = qs.reduce((a,q) => a+(Number(q.precio)||0), 0);
    const adminBtns = S.isAdmin ? `
      <button class="btn-sm accent" onclick="openAddQuote('${iss.id}')">+ Cotizar</button>
      <button class="btn-sm success" onclick="resolveIssue('${iss.id}')">✓ Resolver</button>
      <button class="btn-sm" onclick="openEditIssue('${iss.id}')">✏️</button>` : '';
    return `<div class="issue-card">
      <div class="ic-header">
        <div>
          <span class="badge badge-${iss.urgency.toLowerCase()}">${iss.urgency}</span>
          <div class="ic-title" style="margin-top:6px">${iss.title}</div>
        </div>
        <div class="ic-actions">${adminBtns}</div>
      </div>
      <div class="ic-body">
        ${iss.desc ? `<div class="ic-desc">${iss.desc}</div>` : ''}
        <div class="ic-meta">${iss.fecha||''} ${iss.taller?'· '+iss.taller:''} ${iss.km?'· '+Number(iss.km).toLocaleString()+' km':''}</div>
        ${qs.length ? `<div style="margin-top:10px;border-top:1px solid var(--border);padding-top:10px">
          ${qs.map(q=>`<div class="quote-row">
            <div class="quote-part">${q.parte}</div>
            <div class="quote-price">L ${Number(q.precio||0).toLocaleString(undefined,{minimumFractionDigits:2})}</div>
            <div class="quote-status qs-${q.status.toLowerCase()}">${q.status}</div>
          </div>`).join('')}
          <div class="quote-total">Total: L ${total.toLocaleString(undefined,{minimumFractionDigits:2})}</div>
        </div>` : ''}
      </div>
    </div>`;
  }).join('');
}

function renderCotizaciones(vid) {
  const vIssues = S.issues.filter(i => i.vehicleId === vid);
  const allQ = S.quotes.filter(q => vIssues.some(i => i.id === q.issueId));
  if (!allQ.length) return '<div class="empty"><div class="eico">💰</div><p>Sin cotizaciones registradas</p></div>';
  const total = allQ.reduce((a,q) => a+(Number(q.precio)||0), 0);
  return `<div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:1.25rem">
    ${allQ.map(q => {
      const iss = S.issues.find(i => i.id === q.issueId);
      return `<div class="quote-row">
        <div style="flex:1">
          <div class="quote-part">${q.parte}</div>
          <div style="font-size:11px;color:var(--text-faint);margin-top:2px">${iss?iss.title:''} ${q.proveedor?'· '+q.proveedor:''}</div>
        </div>
        <div class="quote-price">L ${Number(q.precio||0).toLocaleString(undefined,{minimumFractionDigits:2})}</div>
        <div class="quote-status qs-${q.status.toLowerCase()}">${q.status}</div>
        ${S.isAdmin ? `<button class="btn-sm danger" onclick="removeQuote('${q.id}')" style="padding:3px 8px;font-size:11px">✕</button>` : ''}
      </div>`;
    }).join('')}
    <div class="quote-total" style="border-top:1px solid var(--border);margin-top:4px;padding-top:10px">Total estimado: L ${total.toLocaleString(undefined,{minimumFractionDigits:2})}</div>
  </div>`;
}

function renderHistorial(vid, resolved) {
  if (!resolved.length) return '<div class="empty"><div class="eico">📋</div><p>Sin problemas resueltos aún</p></div>';
  return resolved.map(iss => `<div class="issue-card" style="opacity:0.7">
    <div class="ic-header">
      <div><span class="badge badge-resuelto">Resuelto</span><div class="ic-title" style="margin-top:6px">${iss.title}</div></div>
      ${S.isAdmin ? `<button class="btn-sm danger" onclick="deleteIssue('${iss.id}')" style="font-size:11px">🗑️</button>` : ''}
    </div>
    <div class="ic-body"><div class="ic-desc">${iss.desc||''}</div><div class="ic-meta">${iss.fecha||''}</div></div>
  </div>`).join('');
}

// ── PRIORITIES ────────────────────────────────────────
function renderPriorities() {
  const filtUrg    = document.getElementById('filt-urg').value;
  const filtStatus = document.getElementById('filt-status').value;
  const order = { 'Crítico':0,'Urgente':1,'Normal':2,'Preventivo':3 };
  let issues = S.issues
    .filter(i => (!filtUrg || i.urgency === filtUrg))
    .filter(i => filtStatus === 'activo' ? i.status !== 'Resuelto' : filtStatus === 'Resuelto' ? i.status === 'Resuelto' : true)
    .sort((a,b) => (order[a.urgency]||9)-(order[b.urgency]||9));

  const cont = document.getElementById('priority-list');
  if (!issues.length) { cont.innerHTML = '<div class="empty"><div class="eico">✅</div><p>Sin problemas en esta categoría</p></div>'; return; }
  cont.innerHTML = issues.map(iss => {
    const v = S.vehicles.find(x => x.id === iss.vehicleId);
    const qs = S.quotes.filter(q => q.issueId === iss.id);
    const total = qs.reduce((a,q) => a+(Number(q.precio)||0), 0);
    return `<div class="issue-row ${iss.urgency.toLowerCase()}" onclick="openVehicleDetail('${iss.vehicleId}')" style="cursor:pointer">
      <div class="issue-left">
        <div style="display:flex;align-items:center;gap:8px;margin-bottom:3px">
          <span class="badge badge-${iss.urgency.toLowerCase()}">${iss.urgency}</span>
          ${iss.status==='Resuelto'?'<span class="badge badge-resuelto">Resuelto</span>':''}
        </div>
        <div class="issue-vehicle">${v ? v.name : '—'}</div>
        <div class="issue-plate">${v ? (v.plate||'sin placa') : ''}</div>
        <div class="issue-desc">${iss.title}${iss.desc?' — '+iss.desc.slice(0,80)+(iss.desc.length>80?'...':''):''}</div>
      </div>
      <div class="issue-right">
        <div class="issue-date">${iss.fecha||''}</div>
        ${total>0?`<div style="font-family:'DM Mono',monospace;font-size:12px;color:var(--accent)">L ${total.toLocaleString()}</div>`:''}
        ${qs.length?`<div style="font-size:11px;color:var(--text-faint)">${qs.length} cotización${qs.length!==1?'es':''}</div>`:''}
      </div>
    </div>`;
  }).join('');
}

// ── ADD / EDIT ISSUE ──────────────────────────────────
function openAddIssue(preVehicleId = '') {
  if (!S.isAdmin) { showPinModal(); return; }
  document.getElementById('issue-modal-title').textContent = 'Nuevo diagnóstico';
  document.getElementById('i-vehiculo').value = preVehicleId || S.currentVehicleId || '';
  document.getElementById('i-titulo').value = '';
  document.getElementById('i-desc').value = '';
  document.getElementById('i-km').value = '';
  document.getElementById('i-fecha').value = today();
  document.getElementById('i-taller').value = '';
  document.getElementById('i-edit-id').value = '';
  S.editingIssueUrg = '';
  ['critico','urgente','normal','preventivo'].forEach(u => document.getElementById('u-'+u).className = 'urg-btn');
  document.getElementById('overlay-issue').classList.remove('hidden');
}

function openEditIssue(id) {
  if (!S.isAdmin) return;
  const iss = S.issues.find(i => i.id === id);
  if (!iss) return;
  document.getElementById('issue-modal-title').textContent = 'Editar diagnóstico';
  document.getElementById('i-vehiculo').value = iss.vehicleId;
  document.getElementById('i-titulo').value = iss.title;
  document.getElementById('i-desc').value = iss.desc;
  document.getElementById('i-km').value = iss.km || '';
  document.getElementById('i-fecha').value = iss.fecha || today();
  document.getElementById('i-taller').value = iss.taller || '';
  document.getElementById('i-edit-id').value = id;
  setUrg(iss.urgency);
  document.getElementById('overlay-issue').classList.remove('hidden');
}

function setUrg(u) {
  S.editingIssueUrg = u;
  const map = { 'Crítico':'critico','Urgente':'urgente','Normal':'normal','Preventivo':'preventivo' };
  ['critico','urgente','normal','preventivo'].forEach(k => {
    const el = document.getElementById('u-'+k);
    el.className = 'urg-btn' + (map[u]===k ? ' sel-'+k : '');
  });
}

function saveIssue() {
  const vid   = document.getElementById('i-vehiculo').value;
  const title = document.getElementById('i-titulo').value.trim();
  const urg   = S.editingIssueUrg;
  if (!vid)   { toast('⚠️ Selecciona un vehículo'); return; }
  if (!title) { toast('⚠️ Ingresa un título'); return; }
  if (!urg)   { toast('⚠️ Selecciona la urgencia'); return; }

  const editId = document.getElementById('i-edit-id').value;
  if (editId) {
    const idx = S.issues.findIndex(i => i.id === editId);
    if (idx !== -1) {
      S.issues[idx] = { ...S.issues[idx], vehicleId:vid, title, urgency:urg, desc:document.getElementById('i-desc').value, km:document.getElementById('i-km').value, fecha:document.getElementById('i-fecha').value, taller:document.getElementById('i-taller').value };
    }
  } else {
    S.issues.push({ id:uid(), vehicleId:vid, title, urgency:urg, desc:document.getElementById('i-desc').value, km:document.getElementById('i-km').value, fecha:document.getElementById('i-fecha').value, taller:document.getElementById('i-taller').value, status:'Activo' });
  }
  persist();
  apiPost({ action:'saveIssues', issues: S.issues });
  closeModal('overlay-issue');
  renderDashboard();
  if (S.currentVehicleId) { const v = S.vehicles.find(x=>x.id===S.currentVehicleId); if(v) renderDetail(v); }
  toast('✅ Diagnóstico guardado');
}

function resolveIssue(id) {
  const iss = S.issues.find(i => i.id === id);
  if (!iss) return;
  iss.status = 'Resuelto';
  iss.fechaResolucion = today();
  persist();
  apiPost({ action:'saveIssues', issues: S.issues });
  const v = S.vehicles.find(x => x.id === iss.vehicleId);
  if (v) renderDetail(v);
  renderDashboard();
  toast('✅ Problema marcado como resuelto');
}

function deleteIssue(id) {
  if (!confirm('¿Eliminar este diagnóstico?')) return;
  S.issues = S.issues.filter(i => i.id !== id);
  S.quotes = S.quotes.filter(q => q.issueId !== id);
  persist();
  apiPost({ action:'saveIssues', issues: S.issues });
  const v = S.vehicles.find(x => x.id === S.currentVehicleId);
  if (v) renderDetail(v);
  renderDashboard();
  toast('Diagnóstico eliminado');
}

// ── QUOTES ────────────────────────────────────────────
function openAddQuote(issueId) {
  document.getElementById('q-parte').value = '';
  document.getElementById('q-precio').value = '';
  document.getElementById('q-status').value = 'Pendiente';
  document.getElementById('q-proveedor').value = '';
  document.getElementById('q-issue-id').value = issueId;
  document.getElementById('overlay-quote').classList.remove('hidden');
}

function saveQuote() {
  const parte   = document.getElementById('q-parte').value.trim();
  const precio  = document.getElementById('q-precio').value;
  const issueId = document.getElementById('q-issue-id').value;
  if (!parte) { toast('⚠️ Ingresa la pieza o trabajo'); return; }
  S.quotes.push({ id:uid(), issueId, parte, precio:Number(precio)||0, status:document.getElementById('q-status').value, proveedor:document.getElementById('q-proveedor').value });
  persist();
  apiPost({ action:'saveQuotes', quotes: S.quotes });
  closeModal('overlay-quote');
  const iss = S.issues.find(i => i.id === issueId);
  if (iss) { const v = S.vehicles.find(x => x.id === iss.vehicleId); if(v) renderDetail(v, 'cotizaciones'); }
  toast('✅ Cotización agregada');
}

function removeQuote(id) {
  if (!confirm('¿Eliminar esta cotización?')) return;
  S.quotes = S.quotes.filter(q => q.id !== id);
  persist();
  apiPost({ action:'saveQuotes', quotes: S.quotes });
  const v = S.vehicles.find(x => x.id === S.currentVehicleId);
  if (v) renderDetail(v, 'cotizaciones');
  toast('Cotización eliminada');
}

// ── VEHICLES CRUD ─────────────────────────────────────
function openAddVehicle() {
  document.getElementById('veh-modal-title').textContent = 'Agregar vehículo';
  ['v-nombre','v-placa','v-anio','v-color','v-km','v-km-next','v-obs'].forEach(id => { const el=document.getElementById(id); if(el) el.value=''; });
  document.getElementById('v-edit-id').value = '';
  document.getElementById('overlay-vehicle').classList.remove('hidden');
}

function openEditVehicle(id) {
  const v = S.vehicles.find(x => x.id === id);
  if (!v) return;
  document.getElementById('veh-modal-title').textContent = 'Editar vehículo';
  document.getElementById('v-nombre').value  = v.name;
  document.getElementById('v-placa').value   = v.plate || '';
  document.getElementById('v-anio').value    = v.year  || '';
  document.getElementById('v-color').value   = v.color || '';
  document.getElementById('v-km').value      = v.km    || '';
  document.getElementById('v-km-next').value = v.kmNext|| '';
  document.getElementById('v-obs').value     = v.obs   || '';
  document.getElementById('v-tipo').value    = v.type;
  document.getElementById('v-edit-id').value = id;
  document.getElementById('overlay-vehicle').classList.remove('hidden');
}

function saveVehicle() {
  const name = document.getElementById('v-nombre').value.trim();
  if (!name) { toast('⚠️ Ingresa el nombre del vehículo'); return; }
  const editId = document.getElementById('v-edit-id').value;
  const vdata = { name, plate:document.getElementById('v-placa').value.trim().toUpperCase(), year:parseInt(document.getElementById('v-anio').value)||0, type:document.getElementById('v-tipo').value, color:document.getElementById('v-color').value.trim(), km:parseInt(document.getElementById('v-km').value)||0, kmNext:parseInt(document.getElementById('v-km-next').value)||0, obs:document.getElementById('v-obs').value.trim() };
  if (editId) {
    const idx = S.vehicles.findIndex(v => v.id === editId);
    if (idx !== -1) S.vehicles[idx] = { ...S.vehicles[idx], ...vdata };
  } else {
    S.vehicles.push({ id:uid(), ...vdata });
  }
  persist();
  apiPost({ action:'saveVehicles', vehicles: S.vehicles });
  populateVehicleSelect();
  closeModal('overlay-vehicle');
  renderDashboard();
  if (document.getElementById('sec-vehiculos').classList.contains('active')) renderVehicles();
  if (editId && S.currentVehicleId === editId) { const v = S.vehicles.find(x=>x.id===editId); if(v) renderDetail(v); }
  toast('✅ Vehículo guardado');
}

// ── MANTENIMIENTOS ───────────────────────────────────
function populateMantVehicleSelect() {
  ['m-vehiculo','r-vehiculo'].forEach(selId => {
    const sel = document.getElementById(selId);
    if (!sel) return;
    while (sel.options.length > 1) sel.remove(1);
    S.vehicles.forEach(v => sel.add(new Option(`${v.name} (${v.plate||'sin placa'})`, v.id)));
  });
}

function renderMantenimientos() {
  populateMantVehicleSelect();
  const adminBtns = document.getElementById('mant-admin-btns');
  if (adminBtns) adminBtns.innerHTML = S.isAdmin
    ? '<button class="btn-sm accent" onclick="openAddMant()">+ Registrar mantenimiento</button>' : '';

  // Alerts section
  const alertsEl = document.getElementById('mant-alerts');
  const alerts = getMantAlerts();
  if (alerts.length) {
    alertsEl.innerHTML = alerts.map(a => {
      const cls   = a.diff <= 0 ? 'critico' : 'urgente';
      const msg   = a.diff <= 0
        ? `⚠️ ${a.vehicle.name} (${a.vehicle.plate}) — VENCIDO por ${Math.abs(a.diff).toLocaleString()} km`
        : `🔔 ${a.vehicle.name} (${a.vehicle.plate}) — Próximo servicio en ${a.diff.toLocaleString()} km`;
      return `<div class="alert-bar ${cls}">${msg} · Tipo: ${a.latest.tipo}</div>`;
    }).join('');
  } else {
    alertsEl.innerHTML = `<div class="alert-bar ok">✅ Todos los vehículos al día en mantenimiento</div>`;
  }

  // Group by vehicle
  const listEl = document.getElementById('mant-list');
  if (!S.maintenances.length) {
    listEl.innerHTML = '<div class="empty"><div class="eico">🔧</div><p>No hay registros de mantenimiento.<br>Presiona "+ Registrar mantenimiento" para comenzar.</p></div>';
    return;
  }

  const byVehicle = {};
  S.maintenances.forEach(m => {
    if (!byVehicle[m.vehicleId]) byVehicle[m.vehicleId] = [];
    byVehicle[m.vehicleId].push(m);
  });

  listEl.innerHTML = Object.entries(byVehicle).map(([vid, mants]) => {
    const v = S.vehicles.find(x => x.id === vid);
    if (!v) return '';
    const sorted = [...mants].sort((a,b) => Number(b.kmActual)-Number(a.kmActual));
    const latest = sorted[0];
    const kmActual  = Number(v.km) || 0;
    const kmProximo = Number(latest.kmProximo) || 0;
    const pct = kmProximo > 0 ? Math.min(100, Math.round((kmActual / kmProximo) * 100)) : 0;
    const fillColor = pct >= 100 ? 'var(--critico)' : pct >= 85 ? 'var(--urgente)' : 'var(--preventivo)';

    const logsHTML = sorted.map(m => `
      <div class="mant-log">
        <div class="mant-log-left">
          <div style="font-weight:500">${m.tipo}</div>
          <div class="mant-log-date">${m.fecha||''}${m.taller?' · '+m.taller:''}</div>
        </div>
        <div style="display:flex;align-items:center;gap:8px">
          <div class="mant-log-km">${Number(m.kmActual||0).toLocaleString()} km</div>
          ${m.costo ? `<div style="font-size:11px;color:var(--text-muted)">L ${Number(m.costo).toLocaleString()}</div>` : ''}
          ${S.isAdmin ? `<button class="btn-sm danger" onclick="deleteMant('${m.id}')" style="padding:3px 8px;font-size:10px">✕</button>` : ''}
        </div>
      </div>`).join('');

    return `<div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:1.25rem;margin-bottom:14px">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
        <div>
          <div style="font-family:'Syne',sans-serif;font-size:16px;font-weight:700">${typeIcon(v.type)} ${v.name}</div>
          <div style="font-family:'DM Mono',monospace;font-size:12px;color:var(--text-muted)">${v.plate||'sin placa'} · ${kmActual.toLocaleString()} km actuales</div>
        </div>
        ${S.isAdmin ? `<button class="btn-sm accent" onclick="openAddMant('${v.id}')" style="font-size:11px;padding:5px 10px">+ Servicio</button>` : ''}
      </div>
      ${kmProximo > 0 ? `
        <div class="km-progress-wrap">
          <div class="km-progress-label">
            <span>Último: ${Number(latest.kmActual||0).toLocaleString()} km</span>
            <span>Próximo: ${kmProximo.toLocaleString()} km (${pct}%)</span>
          </div>
          <div class="km-progress-bar"><div class="km-progress-fill" style="width:${pct}%;background:${fillColor}"></div></div>
        </div>` : ''}
      <div style="margin-top:10px">${logsHTML}</div>
    </div>`;
  }).join('');
}

function openAddMant(preVehicleId = '') {
  if (!S.isAdmin) { showPinModal(); return; }
  populateMantVehicleSelect();
  document.getElementById('mant-modal-title').textContent = 'Registrar mantenimiento';
  document.getElementById('m-vehiculo').value   = preVehicleId || S.currentVehicleId || '';
  document.getElementById('m-tipo').value       = 'Aceite y filtros';
  document.getElementById('m-km-actual').value  = '';
  document.getElementById('m-km-proximo').value = '';
  document.getElementById('m-fecha').value      = new Date().toISOString().slice(0,10);
  document.getElementById('m-costo').value      = '';
  document.getElementById('m-taller').value     = '';
  document.getElementById('m-obs').value        = '';
  document.getElementById('m-edit-id').value    = '';
  document.getElementById('overlay-mant').classList.remove('hidden');
}

function saveMant() {
  const vid = document.getElementById('m-vehiculo').value;
  const km  = document.getElementById('m-km-actual').value;
  if (!vid) { toast('⚠️ Selecciona un vehículo'); return; }
  if (!km)  { toast('⚠️ Ingresa el kilometraje actual'); return; }

  const editId = document.getElementById('m-edit-id').value;
  const mdata = {
    vehicleId:  vid,
    tipo:       document.getElementById('m-tipo').value,
    kmActual:   Number(km),
    kmProximo:  Number(document.getElementById('m-km-proximo').value) || 0,
    fecha:      document.getElementById('m-fecha').value,
    costo:      parseFloat(document.getElementById('m-costo').value) || 0,
    taller:     document.getElementById('m-taller').value,
    obs:        document.getElementById('m-obs').value
  };

  if (editId) {
    const idx = S.maintenances.findIndex(m => m.id === editId);
    if (idx !== -1) S.maintenances[idx] = { ...S.maintenances[idx], ...mdata };
  } else {
    S.maintenances.push({ id: uid(), ...mdata });
  }

  // Update vehicle's current km if higher
  const v = S.vehicles.find(x => x.id === vid);
  if (v && Number(km) > Number(v.km || 0)) { v.km = Number(km); }

  persist();
  apiPost({ action: 'saveMaintenances', maintenances: S.maintenances });
  closeModal('overlay-mant');
  renderMantenimientos();
  updateNavBadges();
  toast('✅ Mantenimiento registrado');
}

function deleteMant(id) {
  if (!confirm('¿Eliminar este registro de mantenimiento?')) return;
  S.maintenances = S.maintenances.filter(m => m.id !== id);
  persist();
  apiPost({ action: 'saveMaintenances', maintenances: S.maintenances });
  renderMantenimientos();
  toast('Registro eliminado');
}

// ── REVISIONES ────────────────────────────────────────
function renderRevisiones() {
  populateMantVehicleSelect();
  const adminBtns = document.getElementById('rev-admin-btns');
  if (adminBtns) adminBtns.innerHTML = S.isAdmin
    ? '<button class="btn-sm accent" onclick="openAddRev()">+ Agregar revisión</button>' : '';

  const today = new Date(); today.setHours(0,0,0,0);
  const alerts = getRevAlerts();

  // Alerts banner
  const alertsEl = document.getElementById('rev-alerts');
  if (alerts.length) {
    alertsEl.innerHTML = alerts.map(a => {
      const cls = a.daysLeft <= 0 ? 'critico' : 'urgente';
      const msg = a.daysLeft <= 0
        ? `⚠️ ${a.vehicle?.name||'Vehículo'} — ${a.rev.tipo} VENCIDA hace ${Math.abs(a.daysLeft)} días`
        : `🔔 ${a.vehicle?.name||'Vehículo'} — ${a.rev.tipo} vence en ${a.daysLeft} días`;
      return `<div class="alert-bar ${cls}">${msg}</div>`;
    }).join('');
  } else {
    alertsEl.innerHTML = `<div class="alert-bar ok">✅ Todas las revisiones vigentes</div>`;
  }

  const listEl = document.getElementById('rev-list');
  if (!S.revisions.length) {
    listEl.innerHTML = '<div class="empty"><div class="eico">📋</div><p>No hay revisiones registradas.<br>Presiona "+ Agregar revisión" para comenzar.</p></div>';
    return;
  }

  const REV_ICONS = {
    'Revisión técnica':'🔍','SOAT / Seguro':'🛡️','Circulación / Matrícula':'📄',
    'Inspección de frenos':'🛑','Revisión de gases':'💨','Licencia de operación':'📜','Otro':'📋'
  };

  // Sort: vencidas first, then by days left
  const sorted = [...S.revisions].sort((a,b) => {
    const da = a.fechaVence ? new Date(a.fechaVence) : new Date('2099-01-01');
    const db = b.fechaVence ? new Date(b.fechaVence) : new Date('2099-01-01');
    return da - db;
  });

  listEl.innerHTML = sorted.map(r => {
    const v = S.vehicles.find(x => x.id === r.vehicleId);
    const vence = r.fechaVence ? new Date(r.fechaVence) : null;
    vence && vence.setHours(0,0,0,0);
    const daysLeft = vence ? Math.round((vence - today) / (1000*60*60*24)) : null;
    const cls = daysLeft === null ? 'vigente' : daysLeft <= 0 ? 'vencida' : daysLeft <= 30 ? 'proxima' : 'vigente';
    const daysLabel = daysLeft === null ? '' : daysLeft <= 0
      ? `<div class="rev-days" style="color:var(--critico);font-weight:600">Vencida hace ${Math.abs(daysLeft)} días</div>`
      : daysLeft <= 30
        ? `<div class="rev-days" style="color:var(--urgente);font-weight:600">Vence en ${daysLeft} días</div>`
        : `<div class="rev-days" style="color:var(--preventivo)">Vigente — ${daysLeft} días restantes</div>`;

    return `<div class="rev-card ${cls}">
      <div class="rev-icon">${REV_ICONS[r.tipo]||'📋'}</div>
      <div class="rev-info">
        <div class="rev-title">${r.tipo}</div>
        <div class="rev-vehicle">${v?v.name:''} · ${v?v.plate:''}${r.numero?' · #'+r.numero:''}</div>
        <div class="rev-date" style="color:var(--text-muted)">
          ${r.fechaEmision?'Emisión: '+r.fechaEmision:''} 
          ${r.fechaVence?'· Vence: '+r.fechaVence:''}
        </div>
        ${daysLabel}
        ${r.notas?`<div style="font-size:12px;color:var(--text-faint);margin-top:4px">${r.notas}</div>`:''}
      </div>
      ${S.isAdmin ? `<div style="display:flex;flex-direction:column;gap:6px;flex-shrink:0">
        <button class="btn-sm edit" onclick="openEditRev('${r.id}')" style="font-size:11px;padding:4px 10px">✏️</button>
        <button class="btn-sm danger" onclick="deleteRev('${r.id}')" style="font-size:11px;padding:4px 10px">🗑️</button>
      </div>` : ''}
    </div>`;
  }).join('');
}

function openAddRev(preVehicleId = '') {
  if (!S.isAdmin) { showPinModal(); return; }
  populateMantVehicleSelect();
  document.getElementById('rev-modal-title').textContent = 'Registrar revisión';
  document.getElementById('r-vehiculo').value      = preVehicleId || '';
  document.getElementById('r-tipo').value          = 'Revisión técnica';
  document.getElementById('r-fecha-emision').value = new Date().toISOString().slice(0,10);
  document.getElementById('r-fecha-vence').value   = '';
  document.getElementById('r-numero').value        = '';
  document.getElementById('r-notas').value         = '';
  document.getElementById('r-edit-id').value       = '';
  document.getElementById('overlay-rev').classList.remove('hidden');
}

function openEditRev(id) {
  const r = S.revisions.find(x => x.id === id);
  if (!r) return;
  populateMantVehicleSelect();
  document.getElementById('rev-modal-title').textContent  = 'Editar revisión';
  document.getElementById('r-vehiculo').value      = r.vehicleId;
  document.getElementById('r-tipo').value          = r.tipo;
  document.getElementById('r-fecha-emision').value = r.fechaEmision || '';
  document.getElementById('r-fecha-vence').value   = r.fechaVence   || '';
  document.getElementById('r-numero').value        = r.numero       || '';
  document.getElementById('r-notas').value         = r.notas        || '';
  document.getElementById('r-edit-id').value       = id;
  document.getElementById('overlay-rev').classList.remove('hidden');
}

function saveRev() {
  const vid   = document.getElementById('r-vehiculo').value;
  const vence = document.getElementById('r-fecha-vence').value;
  if (!vid)   { toast('⚠️ Selecciona un vehículo'); return; }
  if (!vence) { toast('⚠️ Ingresa la fecha de vencimiento'); return; }

  const editId = document.getElementById('r-edit-id').value;
  const rdata = {
    vehicleId:    vid,
    tipo:         document.getElementById('r-tipo').value,
    fechaEmision: document.getElementById('r-fecha-emision').value,
    fechaVence:   vence,
    numero:       document.getElementById('r-numero').value,
    notas:        document.getElementById('r-notas').value
  };

  if (editId) {
    const idx = S.revisions.findIndex(r => r.id === editId);
    if (idx !== -1) S.revisions[idx] = { ...S.revisions[idx], ...rdata };
  } else {
    S.revisions.push({ id: uid(), ...rdata });
  }

  persist();
  apiPost({ action: 'saveRevisions', revisions: S.revisions });
  closeModal('overlay-rev');
  renderRevisiones();
  updateNavBadges();
  toast('✅ Revisión guardada');
}

function deleteRev(id) {
  if (!confirm('¿Eliminar esta revisión?')) return;
  S.revisions = S.revisions.filter(r => r.id !== id);
  persist();
  apiPost({ action: 'saveRevisions', revisions: S.revisions });
  renderRevisiones();
  updateNavBadges();
  toast('Revisión eliminada');
}

// ── SYNC ─────────────────────────────────────────────
async function apiPost(data) {
  if (!S.scriptUrl) return;
  try { await fetch(S.scriptUrl, { method:'POST', headers:{'Content-Type':'text/plain'}, body: JSON.stringify(data) }); } catch(e) {}
}

async function syncAll(silent = false) {
  if (!S.sheetUrl) { if(!silent) toast('Configura la URL del Sheet en Config'); return; }
  const sheetId = S.sheetUrl.match(/\/spreadsheets\/d\/([a-zA-Z0-9-_]+)/)?.[1];
  if (!sheetId) { if(!silent) toast('⚠️ URL de Sheet inválida'); return; }
  if (!silent) { document.getElementById('sync-banner').style.display='block'; }
  try {
    const [rv, ri, rq, rm, rr] = await Promise.all([
      fetch(`https://docs.google.com/spreadsheets/d/${sheetId}/gviz/tq?tqx=out:csv&sheet=Vehiculos_Mant`),
      fetch(`https://docs.google.com/spreadsheets/d/${sheetId}/gviz/tq?tqx=out:csv&sheet=Diagnosticos`),
      fetch(`https://docs.google.com/spreadsheets/d/${sheetId}/gviz/tq?tqx=out:csv&sheet=Cotizaciones`),
      fetch(`https://docs.google.com/spreadsheets/d/${sheetId}/gviz/tq?tqx=out:csv&sheet=Mantenimientos`),
      fetch(`https://docs.google.com/spreadsheets/d/${sheetId}/gviz/tq?tqx=out:csv&sheet=Revisiones`)
    ]);
    if (rv.ok) { const t=await rv.text(); const d=parseCSVMant(t,'vehicles');     if(d.length) S.vehicles=d; }
    if (ri.ok) { const t=await ri.text(); const d=parseCSVMant(t,'issues');       if(d.length) S.issues=d; }
    if (rq.ok) { const t=await rq.text(); const d=parseCSVMant(t,'quotes');       if(d.length) S.quotes=d; }
    if (rm.ok) { const t=await rm.text(); const d=parseCSVMant(t,'maintenances'); if(d.length) S.maintenances=d; }
    if (rr.ok) { const t=await rr.text(); const d=parseCSVMant(t,'revisions');    if(d.length) S.revisions=d; }
    persist(); renderDashboard(); populateVehicleSelect(); updateNavBadges();
    if(!silent) toast('✅ Datos sincronizados');
  } catch(e) { if(!silent) toast('⚠️ Error al sincronizar'); }
  document.getElementById('sync-banner').style.display='none';
}

function parseCSVMant(text, type) {
  const lines = text.trim().split('\n');
  if (lines.length <= 1) return [];
  return lines.slice(1).map(line => {
    const f=[]; let cur='', inQ=false;
    for (let c of line) { if(c==='"'){inQ=!inQ;}else if(c===','&&!inQ){f.push(cur.trim());cur='';}else{cur+=c;} }
    f.push(cur.trim());
    const clean = f.map(v => v.replace(/^"|"$/g,''));
    if (!clean[0]) return null;
    if (type==='vehicles')     return { id:clean[0],name:clean[1],plate:clean[2],year:clean[3],type:clean[4],color:clean[5],km:clean[6],kmNext:clean[7],obs:clean[8] };
    if (type==='issues')       return { id:clean[0],vehicleId:clean[1],title:clean[2],urgency:clean[3],desc:clean[4],status:clean[5],fecha:clean[6],taller:clean[7],km:clean[8],fechaResolucion:clean[9] };
    if (type==='quotes')       return { id:clean[0],issueId:clean[1],parte:clean[2],precio:clean[3],status:clean[4],proveedor:clean[5] };
    if (type==='maintenances') return { id:clean[0],vehicleId:clean[1],tipo:clean[2],kmActual:clean[3],kmProximo:clean[4],fecha:clean[5],costo:clean[6],taller:clean[7],obs:clean[8] };
    if (type==='revisions')    return { id:clean[0],vehicleId:clean[1],tipo:clean[2],fechaEmision:clean[3],fechaVence:clean[4],numero:clean[5],notas:clean[6] };
    return null;
  }).filter(Boolean);
}

function exportCSV() {
  const rows = [['Vehículo','Placa','Año','Tipo','Km','Problema','Urgencia','Estado','Descripción','Fecha','Cotización Total']];
  S.issues.forEach(iss => {
    const v = S.vehicles.find(x => x.id === iss.vehicleId);
    const total = S.quotes.filter(q=>q.issueId===iss.id).reduce((a,q)=>a+(Number(q.precio)||0),0);
    rows.push([v?.name||'',v?.plate||'',v?.year||'',v?.type||'',v?.km||'',iss.title,iss.urgency,iss.status,iss.desc,iss.fecha,total]);
  });
  const csv = '\uFEFF' + rows.map(r=>r.map(v=>`"${(v||'').toString().replace(/"/g,'""')}"`).join(',')).join('\n');
  const a = Object.assign(document.createElement('a'),{href:URL.createObjectURL(new Blob([csv],{type:'text/csv;charset=utf-8;'})),download:`mantenimiento_${today()}.csv`});
  a.click(); toast('✅ CSV descargado');
}

function clearAll() {
  if (!confirm('¿Borrar todos los datos locales?')) return;
  localStorage.removeItem('mant_vehicles'); localStorage.removeItem('mant_issues'); localStorage.removeItem('mant_quotes');
  S.vehicles=[]; S.issues=[]; S.quotes=[];
  renderDashboard(); toast('Datos borrados');
}

// ── TOAST ─────────────────────────────────────────────
function toast(msg) {
  const el=document.getElementById('toast'); el.textContent=msg; el.classList.add('show');
  clearTimeout(el._t); el._t=setTimeout(()=>el.classList.remove('show'),3000);
}

window.onload = init;
</script>
</body>
</html>
