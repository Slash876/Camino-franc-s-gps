# Camino Francés — Progreso por GPS (sin mapa)

App HTML estática que:
- Suma kilómetros **reales** con el GPS del móvil (navegador).
- Te sitúa virtualmente en el **Camino Francés** (Roncesvalles → Santiago).
- Muestra **enlaces directos** a **Gronze.com** de la localidad y etapa actual.

> _Nota:_ Las distancias por localidad/etapa son **aproximadas** según Gronze. Úsalo como referencia lúdica.

## Cómo publicarlo en HTTPS con **GitHub Pages**

1. Crea un repositorio nuevo en tu GitHub, por ejemplo: `camino-frances-gps`.
2. Sube **estos archivos** al **root** del repo:
   - `index.html` (app)
   - `camino_gps_gronze.html` (copia opcional)
   - `README.md`
3. Ve a **Settings → Pages**.
4. En **Source**, elige **Deploy from a branch**.
5. En **Branch**, selecciona `main` (o `master`) y carpeta `/root` y pulsa **Save**.
6. En 1-2 minutos tendrás la web en `https://<tu-usuario>.github.io/<nombre-del-repo>/` (HTTPS).
7. Abre la página desde el **móvil** y pulsa **Empezar GPS** ⇒ dale permiso al navegador.

### Consejos
- En iPhone (Safari): Ajustes → Safari → Ubicación: **Permitir** (y dentro de la web, “Permitir mientras se usa”).  
- En Android (Chrome): Ajustes de la app → Permisos → Ubicación: **Permitir**.  
- Si el GPS salta y te añade metros de más, usa el botón **“+100 m (ajuste)”** o pausa/reanuda.
- Todo se guarda en el navegador (localStorage). Puedes **Exportar** / **Importar** el progreso.

¡Buen Camino! :shell:
