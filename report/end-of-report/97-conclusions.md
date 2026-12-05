# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones

**AV2:**

<ul>
  <li>
    <strong>Verificación del producto.</strong> Los tres productos de código cuentan con suites automatizadas que se
    ejecutan en cada Pull Request: 229 pruebas en Qualitrack-Platform, 870 en Qualitrack-WebApplication y 174 en
    Qualitrack-MobileApplication, todas aprobadas (sección 6.1). El análisis estático (sección 6.2) no encontró
    vulnerabilidades de seguridad reales en el código: las observaciones del backend son de estilo (697 de PMD, la
    mayoría por sentencias sin llaves), la web tiene 6 errores de lint corregibles y las 11 dependencias vulnerables
    reportadas por npm audit son de desarrollo y no llegan al bundle publicado. La aplicación móvil no presenta
    observaciones.
  </li>
  <li>
    <strong>Revisión de código.</strong> La verificación mostró que casi todos los Pull Requests se integraron sin una
    aprobación formal registrada en GitHub. Es el principal hallazgo de proceso del avance y dio lugar a las reglas de
    revisión de la sección 6.2.2.
  </li>
  <li>
    <strong>Pipeline DevOps.</strong> La integración continua (sección 7.1) y el despliegue continuo a Azure Container
    Apps, Firebase Hosting y GitHub Pages (secciones 7.2 y 7.3) ya funcionan; el último release de cada producto
    (backend v1.2.0, web v2.5.0 y Landing Page v1.1.0) llegó a producción a través de ese pipeline. En cambio, el
    monitoreo continuo (sección 7.4) está diseñado pero todavía no implementado: el código no incluye health checks,
    Application Insights, Crashlytics ni analítica.
  </li>
  <li>
    <strong>Problem Statement.</strong> El Problem Statement de la sección 1.2.2.1 plantea reducir el tiempo
    entre la aparición de una desviación ambiental, su identificación y la acción tomada. El producto actual ya registra
    cuándo se crea, se reconoce y se resuelve cada alerta, y avisa al usuario mediante la campana de notificaciones y un
    correo por cada alerta crítica, lo que permite medir ese tiempo (MTTA y MTTR).
  </li>
  <li>
    <strong>Experimentación.</strong> El Capítulo VIII convirtió las preguntas abiertas del negocio en experimentos
    medibles. Las dos preguntas de mayor puntaje del Question Backlog atacan directamente el Problem Statement: un banner
    de alertas críticas en la web (E01) y una tarjeta de alertas críticas al inicio de la aplicación móvil (E02), ambos
    medidos con el tiempo hasta reconocer una alerta crítica. Esta última responde al assumption de que los responsables
    de calidad no permanecen todo el tiempo en las instalaciones. Como todavía no hay laboratorios piloto con volumen
    suficiente para pruebas A/B, cada experimento se diseñó como prueba con usuarios en los entornos de pruebas, con
    hipótesis nula y alternativa, una regla de decisión fijada antes de la prueba y un plan de recolección, y quedó
    traducido en 16 ítems del To-Be Product Backlog (40 story points).
  </li>
  <li>
    <strong>Responsabilidad ética.</strong> Los experimentos se diseñaron para que ninguna condición de control quite
    información de alertas a los usuarios (ambas conservan la campana y el correo) y para que el tracking plan no
    registre datos personales ni credenciales.
  </li>
</ul>

### Recomendaciones

**AV2:**

<ul>
  <li>
    Implementar primero la instrumentación del To-Be Product Backlog (analítica, asignación a variantes y health check
    del backend), porque sin ella no es posible medir ningún experimento ni operar el monitoreo continuo.
  </li>
  <li>
    Ejecutar E01 antes que E02, como se definió en el Capítulo VIII, para no exponer a los mismos usuarios a dos
    experimentos sobre la atención de alertas al mismo tiempo.
  </li>
  <li>
    Activar en los repositorios de producto la protección de ramas con al menos una aprobación y el pipeline en verde,
    corregir los 6 errores de lint de la web y actualizar las dependencias de desarrollo señaladas por npm audit.
  </li>
  <li>
    Incorporar al pipeline de integración continua de la web los scripts de navegador de Playwright, que hoy se ejecutan
    solo de forma local, y automatizar la distribución del APK de la aplicación móvil.
  </li>
  <li>
    Para el roadmap de los productos: usar los resultados de E01 a E10 para decidir qué variantes se adoptan de forma
    definitiva en la web, la aplicación móvil y la Landing Page.
  </li>
</ul>

## Video App Validation

<p>
El video de validación reúne las sesiones en las que representantes de los dos segmentos objetivo revisaron los
dispositivos IoT, la Frontend Web Application y la Mobile Application de QualiTrack. En cada sesión el entrevistado
recorrió el dashboard, los perfiles ambientales, las alertas, el generador de reportes y la app móvil, y comentó cómo
usaría cada pantalla en su trabajo diario. El registro de cada entrevista, con su inicio en el video, su duración y su
resumen, se presenta en la sección 6.3.2.
</p>

| Campo | Detalle |
|---|---|
| Contenido | Entrevistas de validación con responsables de calidad y supervisión y con personal operativo de laboratorios y almacenes |
| Duración | 24:40 |
| URL | <a href="https://shorturl.fm/d7yHE">https://shorturl.fm/d7yHE</a> |

<p align="center">
  <img src="../../assets/img/chapter-vi/validation-interviews/ricardo-melendrez.png" alt="Captura del video de validación de QualiTrack" width="90%">
</p>
<p align="center"><em>Figura. Captura del video de validación: entrevista con un responsable de control de calidad.</em></p>

## Video About-the-Team

[POR COMPLETAR: resumen del video About-the-Team, pauta de secuencias con el tiempo de inicio de cada sección
(hh:mm:ss), cuadro representativo, URL de la versión publicada en Microsoft Stream y URL de la versión publicada en
YouTube.]

<div style="page-break-after: always;"></div>
