# 🥋 TKD-ILO Management

**Sistema de Gestión de Alumnos y Apoderados**  
Asociación JCHL TKD-ILO · Ilo, Moquegua, Perú

---

## 📋 Descripción

TKD-ILO Management es un sistema web local diseñado para la **Asociación JCHL TKD-ILO**, que permite digitalizar y centralizar el registro de alumnos, apoderados e información institucional de la academia de Taekwondo.

**Desarrollado por:** Kevin Valois Chirinos Lazo  
**Para:** Julio Roman Chirinos Laime (Propietario)  
**Universidad:** Universidad Nacional de Moquegua – Ingeniería de Sistemas

---

## ✨ Características

- 🛡️ **Panel Administrador** – CRUD completo de alumnos y apoderados
- 👁️ **Portal de Consulta** – Vista de solo lectura para personal autorizado
- 🔔 **Alertas de Deudores** – Notificación de alumnos con mensualidad pendiente
- 📄 **Exportación PDF** – Reportes de alumnos y apoderados
- ⚙️ **Configuración** – Cambio de nombre, logo y datos de la academia
- 🎨 **Grados KUP** – Interfaz visual con colores por grado de cinturón
- 🔒 **Connect Timeout** – Bloqueo temporal tras intento fallido de login

---

## 🚀 Instalación

### Requisitos
- Python 3.9 o superior
- Windows 10/11

### Pasos

1. Descomprimir `TKD-ILO-Management.zip`
2. Hacer doble clic en `iniciar.bat`
3. Abrir el navegador en `http://localhost:5000`

O manualmente:
```bash
pip install flask
python app.py
```

---

## 🔑 Credenciales

| Usuario    | Contraseña   | Rol        | Descripción                        |
|------------|--------------|------------|------------------------------------|
| `admin`    | `JCHL2026`   | Admin      | Julio Roman Chirinos Laime         |
| `kevin`    | `TKD-Kevin1` | Admin      | Kevin Valois Chirinos Lazo         |
| `personal` | `TKD-Ilo01`  | Personal   | Acceso de solo lectura             |

---

## 📁 Estructura del Proyecto

```
TKD-ILO-Management/
├── app.py                  # Aplicación principal Flask
├── iniciar.bat             # Inicio rápido Windows
├── requirements.txt        # Dependencias
├── informe_tecnico.html    # Informe técnico completo
├── database/
│   ├── schema.sql          # Esquema + datos de demo
│   └── tkd_ilo.db          # Base de datos SQLite (auto-generada)
├── modules/
│   └── database.py         # Funciones CRUD
├── templates/
│   ├── login.html
│   ├── admin/              # Vistas del administrador
│   └── cliente/            # Vistas del portal de consulta
└── static/
    ├── css/
    ├── js/
    └── img/
```

---

## 🥋 Grados KUP

| Grado    | Color          |
|----------|----------------|
| 10° Kup  | Blanco         |
| 9° Kup   | Blanco P. Amarilla |
| 8° Kup   | Amarillo       |
| 7° Kup   | Amarillo P. Verde |
| 6° Kup   | Verde          |
| 5° Kup   | Verde P. Azul  |
| 4° Kup   | Azul           |
| 3° Kup   | Azul P. Roja   |
| 2° Kup   | Rojo           |
| 1° Kup   | Rojo P. Negra  |
| 1° Dan   | Negro          |

---

## 📊 Evaluación Económica

- **Inversión:** S/. 600 (40h × S/.15/h)
- **Ahorro anual:** S/. 299 (19.93 horas/año)
- **VAN a 3 años:** S/. 118.14
- **TIR:** 23.2%
- **ROI acumulado:** 49.5%
- **Recuperación:** 24.1 meses

---

## 💾 Respaldo

Copiar periódicamente `database/tkd_ilo.db` a USB o nube.

---

*Asociación JCHL TKD-ILO · RUC: 10293812280 · Av. Lino Urquieta, Barrio Episa, Ilo*
