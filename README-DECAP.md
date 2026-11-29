# Givensonweb + Decap CMS - SOLUCION REAL AL 404

## Por que antes daba 404?
Tu pagina era solo index.html estatico. El panel anterior intentaba guardar en una API que no existe en Vercel.
Decap NO guarda en una API inventada: guarda directo en GitHub, y Vercel republica solo.

## Que incluye este ZIP?
- index.html = tu pagina actual (copia la que ya tienes, o usa la de este zip)
- admin/index.html = panel Decap
- admin/config.yml = configuracion Decap
- content/site.json + content/servicios + content/precios = contenido editable

## Paso 1: Subir a GitHub
1. Descomprime en carpeta nueva vacia
2. Sube TODO (no solo index.html) a tu repo givensonweb: index.html + carpeta admin/ + carpeta content/
3. Commit changes

## Paso 2: Activar login con GitHub (solo 1 vez, 5 min)
Decap necesita un servidor OAuth para entrar con GitHub. Opciones faciles:

OPCION A - La mas rapida para probar (sin OAuth):
- En tu PC, corre: npx decap-server
- Entra a https://givensonweb.cl/admin y activa "Local Backend" - puedes probar editar sin login

OPCION B - La definitiva para produccion:
1. Ve a https://github.com/settings/developers -> New OAuth App
   - Homepage: https://givensonweb.cl
   - Callback: https://api.netlify.com/auth/done
2. Copia Client ID y Client Secret
3. Ve a https://app.netlify.com -> Importa tu repo givensonweb (solo para Auth, no para hosting)
4. En Netlify: Site Settings > Access control > OAuth -> Install provider GitHub, pega ID y Secret
5. Listo: entra a https://givensonweb.cl/admin -> Log in with GitHub -> solo tu cuenta puede entrar porque solo tu tienes acceso al repo

OPCION C - Sin Netlify, con Decap OAuth propio en Vercel:
- Despliega https://github.com/decaporg/decap-oauth en Vercel y pon su URL en config.yml base_url

## Paso 3: Editar sin ZIP nunca mas
1. Entra a givensonweb.cl/admin
2. Log in with GitHub
3. Edita Servicios, Precios, Textos, WhatsApp, Redes
4. Publish -> GitHub se actualiza -> Vercel republica en 30 seg para todo el mundo

## Importante
- En config.yml cambia repo: formilgivenelson01/givensonweb por TU usuario/repo real si es diferente
- No borres la carpeta admin/ ni content/ de GitHub
- Si ves 404 en /admin, es porque no subiste la carpeta admin/ completa

Soporte: WhatsApp +56944967589
