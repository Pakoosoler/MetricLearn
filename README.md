# MetricLearn · Plataforma de Evaluación, Métricas y Gestión Educativa

Proyecto inspirado en el sistema de diseño **Tactile Bento EdTech** (`Diseño bbase/`) dentro del ecosistema **Metric-**, pensado para **profesores y alumnos** con sincronización 100% en la nube (Web + Android), métricas automáticas y soporte para **datos privados** y **datos compartidos**.

---

## Despliegue en Vivo (Firebase)

- **URL Pública Oficial:** https://metriclearn.web.app (y https://metriclearn.firebaseapp.com)
- **Consola Firebase:** https://console.firebase.google.com/project/kardia-edu/overview
- **Región de Cloud Firestore:** `eur3` (Europa)

---

## Qué incluye este repositorio

- `web/` — **Aplicación Web funcional** en React 19 + TypeScript + Vite + Tailwind CSS v4 con las 5 vistas principales:
  1. **Dashboard** (KPIs globales automáticos, grupos activos privados/compartidos, radar de seguimiento y notas rápidas).
  2. **Notebooks** (cuaderno de alta densidad con edición por teclado, normalización automática `/10`, `/20`, `/100`, medias por trimestre y final automáticas, fórmulas personalizadas por profesor y exportación CSV).
  3. **Statistics** (plano interactivo del aula por pupitres, lista rápida con % acumulado automático, insignias y avisos a familias).
  4. **Planner** (cuadrícula semanal/diaria por franjas, estándares curriculares, recursos y seguimiento de entregas).
  5. **Summary** (expediente integral del alumno, media global multi-asignatura, evolución por evaluaciones, rendimiento por categorías y **observaciones privadas o compartidas**).
- `firestore.rules` y `firestore.indexes.json` — Reglas de seguridad e índices en Firebase preparadas para separar datos **privados** (`private`) y **compartidos** (`shared`).
- `docs/FIREBASE_SCHEMA.md` — Esquema completo de colecciones y sincronización en tiempo real en la nube Web/Android.
- `docs/AI_MODEL_GUIDE.md` — Recomendación de qué modelo de IA usar en cada fase del proyecto.
- `android/README.md` — Blueprint de arquitectura para la app Android (Kotlin + Jetpack Compose) conectada al mismo Firebase.

---

## Desarrollo local

```bash
cd web
npm install
npm run dev
```

---

## Publicar actualizaciones en Producción (`https://metriclearn.web.app`)

```bash
cd web ; npm run build ; cd ..
npx -y firebase-tools@latest deploy --only hosting
```
