# 📄 Generador de Recibos - Lux Satelital

Herramienta web para generar recibos de pago automáticos para clientes de WISP. Diseñada específicamente para **Lux Satelital**, con formato profesional y descarga directa como imagen PNG.

---

## 🚀 Características

✅ **Gestión de clientes** - Agregar, buscar y eliminar clientes fácilmente  
✅ **Generación automática de recibos** - Con todos los datos del cliente y periodo de servicio  
✅ **Fecha flexible** - Selecciona la fecha del recibo y se calcula automáticamente el periodo (30 días)  
✅ **Descarga como PNG** - Listo para enviar por WhatsApp, email o imprimir  
✅ **Sin conexión a internet** - Funciona 100% offline, nada en la nube  
✅ **Responsive** - Perfecto en computadora, tablet e iPhone  
✅ **Sin dependencias** - Solo HTML, CSS y JavaScript vanilla  

---

## 📱 Cómo usar

### **Opción 1: Online en GitHub Pages (Recomendado)**

1. Ve a: `https://tu-usuario.github.io/recibos-lux/`
2. Busca tu cliente o agrega uno nuevo
3. Ajusta la fecha (si necesario)
4. Dale clic a "Ver recibo"
5. Descarga como PNG con un clic

### **Opción 2: Descargar y abrir en tu computadora**

1. Descarga el archivo `index.html`
2. Haz doble clic para abrirlo en el navegador
3. ¡Listo! Funciona sin instalar nada

### **Opción 3: En iPhone**

1. Abre Safari
2. Navega a: `https://tu-usuario.github.io/recibos-lux/`
3. (Opcional) Clic en Compartir → Añadir a pantalla de inicio

---

## 🛠️ Estructura del proyecto

```
recibos-lux/
├── index.html           # Aplicación completa (un solo archivo)
├── README.md            # Este archivo
└── .gitignore           # Archivos a ignorar en Git
```

---

## 📊 Campos del recibo

**Encabezado:**
- Logo Lux Satelital
- Título "RECIBO DE PAGO"

**Datos principales (varían por cliente):**
- Fecha del recibo
- Nombre del cliente
- Plan contratado
- Monto a pagar
- Forma de pago
- Periodo de servicio (auto-calculado)

**Pie de página:**
- Firma y aclaración (receptor)
- Contacto WhatsApp: 961 269 75 67

---

## ⚙️ Personalización

### Cambiar el número de WhatsApp

Abre `index.html` y busca esta línea:

```javascript
ctx.fillText("📱  961 269 75 67", W / 2, H - 18);
```

Reemplaza `961 269 75 67` con tu número.

### Agregar más clientes iniciales

En `index.html`, busca:

```javascript
const CLIENTES_INICIALES = [
  { id: 1, nombre: "Álvaro Álvarez Hernández", plan: "15 megas", monto: 400, formaPago: "Transferencia" },
  { id: 2, nombre: "María López Gómez", plan: "25 megas", monto: 550, formaPago: "Efectivo" },
];
```

Agrega o edita clientes según necesites.

### Cambiar colores o fuentes

Los estilos CSS están al inicio del archivo. Busca las variables de color:

```css
.header { background: #111; }  /* Negro header */
.btn-primary { background: #111; }  /* Negro botones */
```

---

## 📥 Instalación en GitHub Pages

### Paso 1: Crear repositorio
1. Ve a https://github.com/new
2. Nombre: `recibos-lux`
3. Descripción: "Generador de recibos para WISP Lux Satelital"
4. Selecciona **Public**
5. Crea el repositorio

### Paso 2: Subir archivos
1. Clic en **"Upload files"**
2. Arrastra `index.html` y `README.md`
3. Clic en **"Commit changes"**

### Paso 3: Habilitar Pages
1. Clic en **Settings** (⚙️)
2. En el menú, clic en **Pages**
3. Source: selecciona **main**
4. Clic en **Save**

Espera 1-2 minutos. Tu sitio estará en:
```
https://tu-usuario.github.io/recibos-lux/
```

---

## 🔐 Privacidad y seguridad

- ✅ Todos los datos se guardan **solo en tu navegador** (localStorage)
- ✅ **Nada se envía a servidores** - todo funciona offline
- ✅ Los recibos se generan **localmente** en tu dispositivo
- ✅ Puedes usar completamente sin conexión a internet

---

## 📝 Información de los clientes

El generador almacena localmente:
- Nombre completo
- Plan contratado (ej: "15 megas", "25 megas")
- Monto mensual en $
- Forma de pago (Transferencia, Efectivo, Depósito, Tarjeta)

Puedes editar o eliminar clientes directamente en la app.

---

## 🖨️ Exportación de recibos

Los recibos se descargan como **PNG** con el nombre:
```
Recibo_NombreCliente_YYYY-MM-DD.png
```

Ejemplo: `Recibo_Juan_Perez_Ruiz_2026-06-20.png`

Puedes:
- Enviar por WhatsApp
- Imprimir
- Guardar en drive
- Compartir por email

---

## 🤝 Contribuciones

¿Quieres mejorar este generador? 
- Reporta bugs en Issues
- Sugiere mejoras en Discussions
- Haz un fork y crea pull requests

---

## 📄 Licencia

Este proyecto está disponible para uso personal y comercial. Modifica libremente según tus necesidades.

---

## 📞 Soporte

Si necesitas ayuda:
1. Abre una Issue en GitHub
2. Verifica que el archivo `index.html` esté bien subido
3. Limpia el cache del navegador (Ctrl+Shift+Del)

---

## 🎯 Roadmap (Próximas mejoras)

- [ ] Importar clientes desde CSV
- [ ] Exportar lista de clientes
- [ ] Historial de recibos generados
- [ ] Correo automático de recibos
- [ ] Cambiar logo/marca corporativa
- [ ] Múltiples idiomas

---

**Versión:** 1.0  
**Última actualización:** Junio 2026  
**Compatibilidad:** Chrome, Firefox, Safari, Edge (todos los navegadores modernos)
