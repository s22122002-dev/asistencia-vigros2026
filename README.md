# asistencia-vigros2026
Sistema de control de asistencia con QR
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Control de Asistencia Vigros con QR</title>
  <!-- Librerías necesarias -->
  <script src="https://unpkg.com/html5-qrcode" type="text/javascript"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      margin: 20px;
      background: linear-gradient(135deg, #e6f2ff, #f9f9f9);
      background-attachment: fixed;
      color: #333;
    }

    /* Logo en esquina superior izquierda */
    header img {
      position: absolute;
      top: -7px;
      left: 65px;
      width: 300px;
      height: auto;
    }

    /* Mascota en esquina superior derecha */
    header .mascot {
      position: absolute;
      top: 200px;
      right: 400px;
    }
    header .mascot img {
      width: 250px;
      height: auto;
      border-radius: 12px;
      border: 2px solid #004d99;
      background-color: rgba(255,255,255,0.9);
      padding: 8px;
    }

    h1 {
      color: #004d99;
      background-color: rgba(255,255,255,0.9);
      padding: 14px 20px;
      border-radius: 12px;
      margin-bottom: 25px;
      display: inline-block;
      border: 2px solid #f2c94c;
    }

    h2 {
      color: #006666;
      margin-bottom: 12px;
      border-bottom: 2px solid #f2c94c;
      display: inline-block;
      padding-bottom: 4px;
    }

    .bloque {
      background-color: rgba(255,255,255,0.95);
      border-radius: 12px;
      padding: 18px;
      margin: 25px auto;
      width: 90%;
      box-shadow: 0 4px 10px rgba(0,0,0,0.15);
    }

    .botonera {
      display: flex;
      justify-content: center;
      gap: 15px;
      flex-wrap: wrap;
    }

    button {
      margin: 5px;
      padding: 10px 18px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-weight: bold;
      background-color: #006666;
      color: white;
      transition: all 0.3s ease;
    }
    button:hover { 
      background-color: #004d99; 
      transform: scale(1.05);
    }

    input {
      padding: 10px;
      margin: 6px;
      border-radius: 6px;
      border: 1px solid #ccc;
      width: 220px;
    }

    table {
      margin: 12px auto;
      border-collapse: collapse;
      width: 100%;
    }
    th, td {
      border: 1px solid #ccc;
      padding: 12px;
      text-align: center;
    }
    th { background-color: #004d99; color: white; }
    tr:nth-child(even) { background-color: #f2f2f2; }
    tr:hover { background-color: #e6ffe6; }

    #qrcode { margin-top: 20px; }

    #reader {
      width: 400px;
      border: 2px solid #004d99;
      border-radius: 10px;
      padding: 12px;
      background-color: rgba(230,242,255,0.95);
      margin: auto;
    }

    @media print {
      body { background-color: white; }
      #reader, h2, button, #generadorQR, .mascot { display: none; }
      table { width: 100%; }
    }
  </style>
</head>
<body>
  <!-- Logo y Mascota en cabecera -->
  <header>
    <img src="Logo.jpg" alt="Logo Escuela Secundaria Vicente Guerrero Saldaña">
    <div class="mascot">
      <img src="Mascota.jpg" alt="Mascota ViGROS">
    </div>
  </header>

  <h1>SI Asistencia VIGROS</h1>

  <!-- Opciones -->
  <section class="bloque">
    <h2>Opciones</h2>
    <div class="botonera">
      <button onclick="consultarAsistencias()">Consultar Asistencias</button>
      <button onclick="borrarAsistencias()">Borrar Todas</button>
      <button onclick="imprimirReporte()">Imprimir Reporte</button>
    </div>
  </section>

  <!-- Escáner QR -->
  <section class="bloque">
    <h2>Escáner QR</h2>
    <div id="reader"></div>
  </section>

  <!-- Generador de QR -->
  <section class="bloque">
    <h2>Generador de QR</h2>
    <div id="generadorQR">
      <input type="text" id="nombre" placeholder="Nombre del alumno">
      <input type="text" id="materia" placeholder="Materia">
      <button onclick="generarQR()">Generar QR</button>
      <div id="qrcode"></div>
    </div>
  </section>

  <!-- Asistencias -->
  <section class="bloque">
    <h2>Asistencias Registradas</h2>
    <table id="tablaAsistencias">
      <thead>
        <tr>
          <th>Alumno</th>
          <th>Materia</th>
          <th>Fecha</th>
          <th>Hora</th>
          <th>Acción</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </section>

  <script>
    window.onload = function() {
      consultarAsistencias();
    };

    function registrarAsistencia(qrCodeMessage) {
      const datos = qrCodeMessage.split("|");
      if (datos.length < 2) {
        alert("Formato de QR inválido. Debe ser: Nombre|Materia");
        return;
      }
      const nombre = datos[0];
      const materia = datos[1];
      const fecha = new Date();
      const fechaStr = fecha.toLocaleDateString();
      const horaStr = fecha.toLocaleTimeString();

      const asistencias = JSON.parse(localStorage.getItem("asistencias")) || [];
      asistencias.push({ nombre, materia, fecha: fechaStr, hora: horaStr });
      localStorage.setItem("asistencias", JSON.stringify(asistencias));

      consultarAsistencias();
    }

    function agregarFila(asistencia, index) {
      const tabla = document.getElementById("tablaAsistencias").getElementsByTagName("tbody")[0];
      const nuevaFila = tabla.insertRow();
      nuevaFila.insertCell(0).innerText = asistencia.nombre;
      nuevaFila.insertCell(1).innerText = asistencia.materia;
      nuevaFila.insertCell(2).innerText = asistencia.fecha;
      nuevaFila.insertCell(3).innerText = asistencia.hora;

      const celdaAccion = nuevaFila.insertCell(4);
      const btnEliminar = document.createElement("button");
      btnEliminar.innerText = "Eliminar";
      btnEliminar.onclick = function() { eliminarAsistencia(index); };
      celdaAccion.appendChild(btnEliminar);
    }

    function consultarAsistencias() {
      const tabla = document.getElementById("tablaAsistencias").getElementsByTagName("tbody")[0];
      tabla.innerHTML = "";
      const asistenciasGuardadas = JSON.parse(localStorage.getItem("asistencias")) || [];
      asistenciasGuardadas.forEach((asistencia, index) => {
        agregarFila(asistencia, index);
      });
    }

    function eliminarAsistencia(index) {
      const asistencias = JSON.parse(localStorage.getItem("asistencias")) || [];
      asistencias.splice(index, 1);
      localStorage.setItem("asistencias", JSON.stringify(asistencias));
      consultarAsistencias();
      alert("Asistencia eliminada.");
    }

    function borrarAsistencias() {
      localStorage.removeItem("asistencias");
      consultarAsistencias();
      alert("Todas las asistencias han sido borradas.");
    }

    function imprimirReporte() {
      window.print();
    }

    function onScanSuccess(decodedText, decodedResult) {
      registrarAsistencia(decodedText);
      alert("Asistencia registrada: " + decodedText);
    }

    function onScanFailure(error) {
      // Ignorar errores menores
    }

    let html5QrcodeScanner = new Html5QrcodeScanner(
      "reader", { fps: 10, qrbox: 250 });
    html5QrcodeScanner.render(onScanSuccess, onScanFailure);

    function generarQR() {
      const nombre = document.getElementById("nombre").value.trim();
      const materia = document.getElementById("materia").value.trim();

      if (!nombre || !materia) {
        alert("Por favor ingresa nombre y materia.");
        return;
      }

      const textoQR = nombre + "|" + materia;
      document.getElementById("qrcode").innerHTML = "";
      new QRCode(document.getElementById("qrcode"), {
        text: textoQR,
        width: 200,
        height: 200
      });
    }
  </script>
</body>
</html>
