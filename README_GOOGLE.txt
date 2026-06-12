ATLAS CREATIVE - GOOGLE REAL

Para que salga el selector real de cuentas de Google:

1) Ve a Firebase: https://console.firebase.google.com/
2) Crea un proyecto.
3) En Authentication > Sign-in method activa Google.
4) En Project settings > General > Your apps crea una app web.
5) Copia los datos apiKey, authDomain, projectId y appId.
6) Puedes pegarlos de dos formas:
   - En la web: botón "Configurar Google real" en la pantalla de login.
   - O en el archivo firebase-config.js.
7) Publica la web en HTTPS, por ejemplo Vercel o Netlify.
8) En Firebase > Authentication > Settings > Authorized domains añade tu dominio.

Sin esos datos no existe Google real: Google exige Client ID, dominio autorizado y HTTPS.
