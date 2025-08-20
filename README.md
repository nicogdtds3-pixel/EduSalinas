<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Docentes - Institución Educativa</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body { font-family: Arial, sans-serif; background: #f9f9f9; margin: 0; padding: 20px;}
    h1 { color: #2c3e50; }
    .docentes-container { display: flex; flex-wrap: wrap; gap: 20px; }
    .docente-card {
      background: #fff;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      padding: 20px;
      width: 300px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .docente-card img {
      width: 100px;
      height: 100px;
      object-fit: cover;
      border-radius: 50%;
      margin-bottom: 15px;
    }
    .docente-card h2 { margin: 0; font-size: 1.2em; color: #34495e;}
    .docente-card p { margin: 5px 0; color: #555;}
  </style>
</head>
<body>
  <h1>Información de los Docentes</h1>
  <div class="docentes-container" id="docentes-container">
    <!-- Aquí se mostrará la información de los docentes -->
  </div>
  <script>
    // Ejemplo de datos de los docentes
    const docentes = [
      {
        nombre: "Ana María González",
        especialidad: "Matemáticas",
        email: "ana.gonzalez@institucion.edu",
        foto: "https://randomuser.me/api/portraits/women/44.jpg"
      },
      {
        nombre: "Carlos Pérez",
        especialidad: "Lengua y Literatura",
        email: "carlos.perez@institucion.edu",
        foto: "https://randomuser.me/api/portraits/men/32.jpg"
      },
      {
        nombre: "Lucía Ramírez",
        especialidad: "Ciencias Naturales",
        email: "lucia.ramirez@institucion.edu",
        foto: "https://randomuser.me/api/portraits/women/65.jpg"
      }
    ];

    // Mostrar docentes en la página
    function mostrarDocentes() {
      const contenedor = document.getElementById("docentes-container");
      docentes.forEach(docente => {
        const card = document.createElement("div");
        card.className = "docente-card";
        card.innerHTML = `
          <img src="${docente.foto}" alt="Foto de ${docente.nombre}">
          <h2>${docente.nombre}</h2>
          <p><strong>Especialidad:</strong> ${docente.especialidad}</p>
          <p><strong>Email:</strong> <a href="mailto:${docente.email}">${docente.email}</a></p>
        `;
        contenedor.appendChild(card);
      });
    }

    mostrarDocentes();
  </script>
</body>
</html> 
