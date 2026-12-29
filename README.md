# Elisa Horta

Sitio web de **Elisa Horta**, psicóloga clínica en Bogotá, Colombia. Atiende de forma presencial y virtual.

🌐 [elisahorta.com.co](https://elisahorta.com.co)

## Qué ofrece el sitio

- Información sobre Elisa, su experiencia y sus enfoques terapéuticos
- Solicitud de citas en línea
- Blog sobre salud mental y bienestar emocional
- Catálogo de productos
- Formulario de contacto

## Cómo está organizado

- **`frontend/`**: el sitio web que ven los visitantes (Next.js)
- **`backend/`**: el panel donde se administra el contenido (Strapi)

## Cómo ejecutarlo

Requiere Node.js 22 y Yarn. En cada carpeta, copia `.env.example` (a `.env` en `backend/` y a `.env.local` en `frontend/`) y completa los valores.

```bash
# Panel de contenido: http://localhost:1337/admin
cd backend
yarn install
yarn develop
```

```bash
# Sitio web, en otra terminal: http://localhost:3000
cd frontend
yarn install
yarn dev
```

## Licencia

Proyecto privado y confidencial. Desarrollado por shzTech.dev.
