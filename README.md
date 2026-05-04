# Ecowool

const modules = [
  { name: 'Calidad',         pct: 50,  total: 2,  done: 1,  pending: 1, fecha: 'Abr 2026', stopper: 'Trazabilidad QC-OV' },
  { name: 'Configuración',   pct: 100, total: 5,  done: 5,  pending: 0, fecha: 'May 2026', stopper: null },
  { name: 'Contabilidad',    pct: 85,  total: 5,  done: 3,  pending: 2, fecha: 'Abr 2026', stopper: 'Costos e inventario / validaciones' },
  { name: 'Contactos',       pct: 100, total: 1,  done: 1,  pending: 0, fecha: 'Mar 2026', stopper: null },
  { name: 'CRM',             pct: 93,  total: 3,  done: 1,  pending: 2, fecha: 'Abr 2026', stopper: 'Validaciones y filtros' },
  { name: 'Fabricación',     pct: 80,  total: 10, done: 6,  pending: 4, fecha: 'Abr 2026', stopper: 'Dependencia contable (peletizado)' },
  { name: 'Facturación',     pct: 100, total: 2,  done: 2,  pending: 0, fecha: 'Abr 2026', stopper: null },
  { name: 'Inventario',      pct: 100, total: 1,  done: 1,  pending: 0, fecha: 'Abr 2026', stopper: null },
  { name: 'Mantenimiento',   pct: 100, total: 1,  done: 1,  pending: 0, fecha: 'Mar 2026', stopper: null },
  { name: 'Manufactura',     pct: 90,  total: 2,  done: 1,  pending: 1, fecha: 'Abr 2026', stopper: 'Botón de pausa' },
  { name: 'Marketing',       pct: 50,  total: 2,  done: 1,  pending: 1, fecha: 'May 2026', stopper: 'Sincronización contactos' },
  { name: 'Tablero',         pct: 100, total: 1,  done: 1,  pending: 0, fecha: 'Mar 2026', stopper: null },
  { name: 'Ventas',          pct: 100, total: 3,  done: 3,  pending: 0, fecha: 'Abr 2026', stopper: null },
];

function barColor(pct) {
  if (pct === 100) return '#1D9E75';
  if (pct >= 85)  return '#378ADD';
  if (pct >= 70)  return '#EF9F27';
  return '#E24B4A';
}

function statusTag(pct) {
  if (pct === 100) return '<span class="eco-status done">Completo</span>';
  if (pct >= 85)   return '<span class="eco-status prog">En progreso</span>';
  return '<span class="eco-status pend">Posible desviación</span>';
}

let currentFilter = 'all';
let chartInstance = null;

function filterModules(type, btn) {
  currentFilter = type;
  document.querySelectorAll('.eco-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  renderList();
  renderChart();
}

function filteredModules() {
  if (currentFilter === 'done')     return modules.filter(m => m.pct === 100);
  if (currentFilter === 'progress') return modules.filter(m => m.pct > 0 && m.pct < 100);
  if (currentFilter === 'risk')     return modules.filter(m => m.pct < 85);
  return modules;
}

function renderList() {
  const list = document.getElementById('module-list');
  const data = filteredModules();
  list.innerHTML = data.map(m => `
    <div class="eco-row" title="${m.name}: ${m.pct}% — ${m.done}/${m.total} actividades — Entrega: ${m.fecha}">
      <span class="eco-row-name">${m.name}</span>
      <div class="eco-bar-bg">
        <div class="eco-bar-fill" style="width:${m.pct}%;background:${barColor(m.pct)};"></div>
      </div>
      <span class="eco-pct">${m.pct}%</span>
      ${statusTag(m.pct)}
    </div>
  `).join('');
}

function renderChart() {
  const data = filteredModules();
  const labels = data.map(m => m.name);
  const done   = data.map(m => m.done);
  const pend   = data.map(m => m.pending);

  const wrapH = Math.max(200, data.length * 28 + 80);
  document.querySelector('.eco-chart-wrap').style.height = wrapH + 'px';

  if (chartInstance) chartInstance.destroy();
  chartInstance = new Chart(document.getElementById('actChart'), {
    type: 'bar',
    data: {
      labels,
      datasets: [
        { label: 'Completadas', data: done, backgroundColor: '#1D9E75', borderRadius: 3 },
        { label: 'Pendientes',  data: pend, backgroundColor: '#E24B4A', borderRadius: 3 },
      ]
    },
    options: {
      indexAxis: 'y',
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: { display: false },
        tooltip: { callbacks: { label: ctx => ` ${ctx.dataset.label}: ${ctx.parsed.x}` } }
      },
      scales: {
        x: { stacked: true, ticks: { stepSize: 1, font: { size: 11 } }, grid: { color: 'rgba(128,128,128,0.1)' } },
        y: { stacked: true, ticks: { font: { size: 11 } }, grid: { display: false } }
      }
    }
  });
}

function renderStoppers() {
  const list = document.getElementById('stopper-list');
  const active = modules.filter(m => m.stopper);
  list.innerHTML = active.map(m => `
    <li class="eco-stopper-item">
      <span class="eco-dot" style="background:${barColor(m.pct)};"></span>
      <span class="eco-stopper-mod">${m.name}</span>
      <span class="eco-stopper-desc">${m.stopper} <span style="color:var(--color-text-tertiary);font-size:11px;">(${m.fecha})</span></span>
    </li>
  `).join('');
}

function animateHoursBar() {
  const bar = document.getElementById('hoursBar');
  setTimeout(() => { bar.style.width = '51%'; }, 200);
}

renderList();
renderChart();
renderStoppers();
animateHoursBar();
</script>
