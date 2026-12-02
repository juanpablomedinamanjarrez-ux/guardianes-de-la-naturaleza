// Carga los archivos HTML dentro de los espacios de la página.
async function cargarComponente(id, archivo) {
  try {
    const respuesta = await fetch(archivo);

    if (!respuesta.ok) {
      throw new Error("No se pudo cargar " + archivo);
    }

    const contenido = await respuesta.text();
    document.getElementById(id).innerHTML = contenido;
  } catch (error) {
    console.error(error);
  }
}

// Se cargan las tres partes principales del sitio.
async function iniciarPagina() {
  await Promise.all([
    cargarComponente("header", "componentes/header.html"),
    cargarComponente("main", "componentes/main.html"),
    cargarComponente("footer", "componentes/footer.html")
  ]);
}

iniciarPagina();
