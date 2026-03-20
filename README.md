[README (1).md](https://github.com/user-attachments/files/26148365/README.1.md)
# 💰 GastosClaros

> Controlá tus finanzas personales de forma simple, clara y sin complicaciones.

![GastosClaros](https://img.shields.io/badge/version-1.0.0-6c63ff?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML-single--file-ff5c6a?style=for-the-badge&logo=html5)
![Supabase](https://img.shields.io/badge/Supabase-connected-4ecba3?style=for-the-badge&logo=supabase)
![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-ffb547?style=for-the-badge&logo=github)

---

## 🌐 Demo en vivo

👉 **[https://malachacksdevs.github.io/GastosClaros](https://malachacksdevs.github.io/GastosClaros)**

---

## ✨ Funcionalidades

- 🔐 **Login y registro** con email via Supabase Auth
- ➕ **Agregar gastos** con concepto, monto y fecha
- 📋 **Tabla dinámica** con todos tus gastos
- 💰 **Total automático** al pie de la tabla
- 📊 **Estadísticas** de total, cantidad y promedio
- 🗑️ **Eliminar gastos** con un click
- 📱 **100% responsive** — funciona en celular y desktop
- 🌑 **Diseño oscuro moderno**

---

## 🛠️ Stack tecnológico

| Tecnología | Uso |
|---|---|
| HTML + CSS + JS | Todo en un solo archivo |
| [Supabase](https://supabase.com) | Base de datos + autenticación |
| [GitHub Pages](https://pages.github.com) | Hosting gratuito |

---

## 🗄️ Estructura de la base de datos

Tabla `gastos` en Supabase:

```sql
CREATE TABLE gastos (
  id         uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id    uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  concepto   text NOT NULL,
  monto      numeric(10,2) NOT NULL,
  fecha      date DEFAULT CURRENT_DATE,
  created_at timestamp DEFAULT now()
);
```

---

## 🚀 Cómo correrlo localmente

1. Cloná el repo:
```bash
git clone https://github.com/malachacksdevs/GastosClaros.git
```

2. Abrí `index.html` en tu navegador — ¡listo, sin dependencias!

---

## 👤 Autor

Hecho con 💜 por **malachacksdevs**

---

> *"La claridad financiera empieza con un solo gasto anotado."*
