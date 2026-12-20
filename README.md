<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Calculadora de propinas</title>
<style>
  :root {
    --fondo: #e9eef6;
    --tinta: #14213d;
    --tinta-suave: #4a5876;
    --acento: #2e5bff;
    --panel: #ffffff;
    --linea: #cfd8e8;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 16px;
    background: var(--fondo);
    color: var(--tinta);
    font-family: ui-rounded, "Segoe UI", system-ui, sans-serif;
  }
  main {
    width: 100%;
    max-width: 420px;
    background: var(--panel);
    border: 2px solid var(--tinta);
    border-radius: 18px;
    padding: 24px;
    box-shadow: 6px 6px 0 var(--tinta);
  }
  h1 { margin: 0 0 20px; font-size: 1.5rem; }
  label, legend { display: block; margin-bottom: 6px; font-weight: 600; color: var(--tinta-suave); }
  fieldset { border: 0; padding: 0; margin: 0 0 18px; }
  input[type="number"] {
    width: 100%;
    padding: 12px;
    font-size: 1.1rem;
    border: 2px solid var(--linea);
    border-radius: 10px;
    margin-bottom: 18px;
    color: var(--tinta);
  }
  input:focus-visible, button:focus-visible { outline: 3px solid var(--acento); outline-offset: 2px; }
  .porcentajes { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
  .porcentajes button {
    padding: 10px 0;
    font-size: 1rem;
    font-weight: 600;
    border: 2px solid var(--linea);
    border-radius: 10px;
    background: #fff;
    color: var(--tinta);
    cursor: pointer;
  }
  .porcentajes button[aria-pressed="true"] {
    background: var(--acento);
    border-color: var(--acento);
    color: #fff;
  }
  .resultado { border-top: 2px dashed var(--linea); padding-top: 16px; }
  .fila { display: flex; justify-content: space-between; padding: 6px 0; color: var(--tinta-suave); }
  .fila strong { color: var(--tinta); font-variant-numeric: tabular-nums; }
  .por-persona {
    margin-top: 12px;
    padding: 14px;
    background: var(--tinta);
    color: #fff;
    border-radius: 12px;
    display: flex;
    justify-content: space-between;
    align-items: baseline;
  }
  .por-persona output { font-size: 1.8rem; font-weight: 700; font-variant-numeric: tabular-nums; }
</style>
</head>
<body>
<main>
  <h1>Calculadora de propinas</h1>

  <label for="cuenta">Cuenta (€)</label>
  <input id="cuenta" type="number" min="0" step="0.01" inputmode="decimal" placeholder="0,00">

  <fieldset>
    <legend>Propina</legend>
    <div class="porcentajes" id="porcentajes">
      <button type="button" data-p="0" aria-pressed="false">0%</button>
      <button type="button" data-p="5" aria-pressed="false">5%</button>
      <button type="button" data-p="10" aria-pressed="true">10%</button>
      <button type="button" data-p="15" aria-pressed="false">15%</button>
    </div>
  </fieldset>

  <label for="personas">Personas</label>
  <input id="personas" type="number" min="1" step="1" value="1" inputmode="numeric">

  <section class="resultado" aria-live="polite">
    <div class="fila"><span>Propina</span><strong id="propina">0,00 €</strong></div>
    <div class="fila"><span>Total</span><strong id="total">0,00 €</strong></div>
    <div class="por-persona"><span>Por persona</span><output id="persona">0,00 €</output></div>
  </section>
</main>

<script>
  const cuenta = document.getElementById("cuenta");
  const personas = document.getElementById("personas");
  const botones = document.querySelectorAll("#porcentajes button");
  let porcentaje = 10;

  const euros = n => n.toLocaleString("es-ES", { style: "currency", currency: "EUR" });

  function calcular() {
    const importe = parseFloat(cuenta.value) || 0;
    const gente = Math.max(1, parseInt(personas.value, 10) || 1);
    const propina = importe * porcentaje / 100;
    const total = importe + propina;
    document.getElementById("propina").textContent = euros(propina);
    document.getElementById("total").textContent = euros(total);
    document.getElementById("persona").textContent = euros(total / gente);
  }

  botones.forEach(b => b.addEventListener("click", () => {
    porcentaje = Number(b.dataset.p);
    botones.forEach(x => x.setAttribute("aria-pressed", x === b));
    calcular();
  }));

  cuenta.addEventListener("input", calcular);
  personas.addEventListener("input", calcular);
  calcular();
</script>
</body>
</html>
