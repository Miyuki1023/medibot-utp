# MediBot — Chatbot Inteligente de Atención Médica

Prototipo funcional desarrollado para el curso **Herramientas de Desarrollo Profesional - TIC** (Universidad Tecnológica del Perú).

## Arquitectura y Tecnologías
- **Interfaz y Dashboard:** Streamlit + Plotly
- **IA Generativa:** Google Gemini API (Prompt de sistema con delimitadores, *few-shot* y encadenamiento JSON)
- **Automatización de notificaciones:** SMTP (correo electrónico) + WAHA (WhatsApp HTTP API)
- **Persistencia:** PostgreSQL (Supabase) con fallback a SQLite local
- **Despliegue:** Render (backend/frontend) + Supabase (base de datos)
- **Contenerización y CI/CD:** Docker, Docker Compose y GitHub Actions

## Ejecución con un solo comando
1. Copiar `.env.example` a `.env` y completar `GEMINI_API_KEY`, `DATABASE_URL` y credenciales SMTP.
2. Levantar los servicios:
   ```bash
   docker compose up -d --build
   ```

## Despliegue en Producción
- **Render:** Conectar repositorio GitHub y configurar variables de entorno
- **Supabase:** Ejecutar migraciones SQL para crear tablas
- **Vercel:** No aplica (Streamlit no es compatible con Vercel estático)

## Estructura del Proyecto
- `app/main.py` - Interfaz Streamlit (frontend + backend)
- `app/database.py` - Capa de datos (PostgreSQL/SQLite)
- `app/ai_service.py` - IA con Google Gemini
- `app/automation.py` - Orquestación de agendamiento
- `app/email_service.py` - Notificaciones por correo
- `app/whatsapp_service.py` - Notificaciones por WhatsApp (WAHA)
- `tests/test_medibot.py` - Pruebas unitarias con pytest