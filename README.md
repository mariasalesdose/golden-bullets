# Golden Bullets

Plataforma web de revisión de contactos: filtros por tipo (A1, A2, B, Otros), reclasificación persona a persona, notas con histórico, estado de empresas, consultor a cargo, directorio de empresas y exportación a Excel.

## Arquitectura

- **Frontend estático** (`index.html`, `config.js`), desplegado en Vercel. Sin paso de build.
- **Supabase**: autenticación (email y contraseña), tablas de cambios compartidos y bucket privado `datos` con los registros.
- Este repositorio **no contiene datos personales**. Los registros se descargan del bucket privado solo después de iniciar sesión, y únicamente si el email está en la tabla `miembros`.

## Seguridad

- `config.js` contiene la URL del proyecto y la clave *publicable* de Supabase, que está pensada para el navegador. El acceso a los datos lo controlan las políticas RLS.
- Nunca subas aquí claves `service_role`/`secret`, ni archivos `.json`, `.csv` o `.xlsx` con datos.
- Altas y bajas de usuarios: crear el usuario en Supabase (Authentication → Users) y añadir su email a la tabla `miembros`.

## Despliegue

Importar el repositorio en Vercel (framework: Other, sin comando de build, directorio raíz `/`).

## Cierre del proyecto

Eliminar el proyecto de Vercel, el proyecto de Supabase (o el bucket `datos` y las tablas) y este repositorio.
