<html>
<body>

<hr>
<h1>CI/CD para ForestAppPhone</h1>
<h2>Contexto del Proyecto</h2>
<p><code inline="">forestAppPhone</code> es una app móvil desarrollada en React Native. Para aplicar CI/CD (Integración y Entrega Continua), el flujo podria ser:</p>
<ol>
<li>
<p><strong>PLAN &amp; CODE</strong> → Desarrollo en GitHub.</p>
</li>
<li>
<p><strong>BUILD</strong> → Compilación del proyecto.</p>
</li>
<li>
<p><strong>TEST</strong> → Ejecución de pruebas automáticas.</p>
</li>
<li>
<p><strong>RELEASE</strong> → Generación de APK/IPA listo para distribución.</p>
</li>
<li>
<p><strong>DEPLOY</strong> → Publicación en Play Store, TestFlight o distribución a testers.</p>
</li>
<li>
<p><strong>MONITOR</strong> → Monitoreo de errores y rendimiento en producción.</p>
</li>
</ol>
<hr>
<h2>Herramientas Recomendadas</h2>

Etapa | Herramienta | Descripción | Alternativas
-- | -- | -- | --
Repositorio | GitHub | Almacenamiento del código y control de versiones. | GitLab, Bitbucket
Integración Continua (CI) | GitHub Actions | Automatización de tests y builds. | Jenkins, GitLab CI
Builds de App | EAS Build (Expo) | Compilación en la nube (si se usa Expo). | Fastlane, AppCenter
Testing | Jest + Detox | Pruebas unitarias y end-to-end. | Appium, Selenium
Entrega Continua (CD) | Fastlane | Automatización de subida a Play Store y App Store Connect. | Bitrise, AppCenter
Monitorización | Sentry | Captura de errores en producción. | Firebase Crashlytics


<hr>
<h2>Arquitectura de CI/CD</h2>
<pre><code class="language-mermaid">flowchart TD
  A[Push a GitHub] --&gt; B[GitHub Actions]
  B --&gt; C{¿Tests pasan?}
  C -- Sí --&gt; D[Generar APK/IPA con EAS Build o Fastlane]
  D --&gt; E[Subir build a Play Store / TestFlight]
  E --&gt; F[Monitorear con Sentry]
  C -- No --&gt; G[Enviar alerta de fallo]
</code></pre>
<hr>
<h2>Servicios a Integrar</h2>
<ul>
<li>
<p><strong>GitHub Actions</strong> → Para ejecutar pipelines automáticos en cada push o pull request.</p>
</li>
<li>
<p><strong>EAS Build (Expo)</strong> → Para construir APKs/IPAs en la nube sin necesidad de entorno local de compilación.</p>
</li>
<li>
<p><strong>Fastlane</strong> → Para automatizar la publicación en las stores.</p>
</li>
<li>
<p><strong>Sentry o Firebase Crashlytics</strong> → Para captura de errores en producción.</p>
</li>
<li>
<p><strong>Jest</strong> → Testing de unidades en componentes de React Native.</p>
</li>
<li>
<p><strong>Detox</strong> → Testing de flujos completos (end-to-end) en la app móvil.</p>
</li>
</ul>
<hr>
</body>
</html>


![img](https://res.cloudinary.com/jguevaral/image/upload/v1745677685/expo_cxh7r7.png)


![cicd-forestapp](https://res.cloudinary.com/jguevaral/image/upload/v1745677986/cicd_vwkdcb.svg)![ci/cd](https://testrigor.com/wp-content/uploads/2023/12/CICD-Tools.png)