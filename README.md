<div align="center">

# 🌱 La Feria CR

**App para que los agricultores de las ferias publiquen sus productos y los compradores les escriban por WhatsApp.**

> *El conocimiento es del pueblo.*

</div>

---

> 🔒 **El código de este proyecto es privado.** La app maneja datos de personas reales (agricultores y compradores) y está pensada para entregarse a un gobierno local. Aquí se muestra qué hace y cómo se ve.

## Qué hace

| Para quién | Funciones |
|---|---|
| 🧑‍🌾 **Agricultores** | Publican sus productos con foto, precio por unidad (kilo, manojo, docena…) y disponibilidad |
| 🛒 **Compradores** | Buscan en el catálogo de la feria y escriben al agricultor por **WhatsApp** con un toque |
| 🛡 **Administración** | Aprueba agricultores, bloquea cuentas y ve un resumen con números |
| 🤖 **Asistente de IA** | Responde sobre precios, qué hay disponible, recetas e ideas para vender. Corre **en el propio servidor** con un modelo abierto de NVIDIA: sin internet ni costo por mensaje |

## Seguridad

- Contraseñas cifradas (PBKDF2-SHA256)
- Verificación con código de 6 dígitos por correo o SMS
- Servidor central: todos los celulares ven los mismos datos

## Capturas

*(Agrega aquí capturas de la app en la carpeta `capturas/`)*

## Tecnologías

`Python` · `Flet` (Android y escritorio) · `FastAPI` · `SQLite` · `Ollama` · `Nemotron 3 Nano`
