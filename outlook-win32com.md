---
description: Patrón para enviar correos y guardar borradores en Outlook desde Python usando win32com. Usar cuando el usuario necesite automatizar el envío de correos con HTML y adjuntos desde Windows, o entender por qué un correo no se envía/guarda correctamente.
---

Automatización de Outlook desde Python en Windows. Requiere Outlook instalado y abierto en la sesión.

## Dependencias

```python
import win32com.client as win32
import os
```

Instalar: `pip install pywin32`

---

## Patrón base: crear y enviar/guardar correo

```python
def enviar_outlook(*, to: str, subject: str, html: str, attachments: list[str], modo: str):
    outlook = win32.Dispatch("outlook.application")
    mail = outlook.CreateItem(0)   # 0 = MailItem

    mail.To = to                   # "a@enel.com; b@enel.com"
    mail.Subject = subject
    mail.HTMLBody = html

    for p in attachments:
        if p and os.path.exists(p):
            mail.Attachments.Add(os.path.abspath(p))  # ← siempre ruta absoluta

    if modo.lower() == "enviar":
        mail.Send()    # envía directamente
    else:
        mail.Save()    # guarda en Borradores
```

---

## Modos de operación

| `modo` | Comportamiento | Cuándo usar |
|---|---|---|
| `"borrador"` | `mail.Save()` → carpeta Borradores | Revisión antes de enviar |
| `"enviar"` | `mail.Send()` → envío inmediato | Automatización productiva |
| `"solo_excel"` | No llama a Outlook | Solo generar archivos locales |

---

## Formato del destinatario

```python
# Un destinatario
mail.To = "nombre@enel.com"

# Múltiples (separar con ";")
mail.To = "a@enel.com; b@enel.com; c@enel.com"

# CC y BCC (opcional)
mail.CC = "jefe@enel.com"
mail.BCC = "copia@enel.com"
```

---

## Adjuntos

```python
# Siempre usar ruta absoluta para evitar errores de resolución
for p in attachments:
    if p and os.path.exists(p):
        mail.Attachments.Add(os.path.abspath(p))
```

Si el archivo no existe, Outlook levanta una excepción COM. Verificar existencia antes de adjuntar.

---

## HTML en el cuerpo

```python
mail.HTMLBody = html_string   # HTML completo, incluyendo estilos inline
```

- Outlook renderiza un subconjunto de HTML/CSS. Usar **estilos inline** siempre.
- No usar CSS externo ni `<style>` en el `<head>` — Outlook lo ignora.
- Imágenes externas pueden ser bloqueadas. Usar base64 embebido para garantizar que se vean.

---

## Requisitos del entorno

- **Outlook debe estar abierto** en la sesión del usuario (o al menos inicializado).
- Si se ejecuta desde un proceso sin sesión de escritorio (ej. tarea programada), Outlook no puede iniciarse — en ese caso usar SMTP directamente.
- Requiere Windows; no funciona en Linux/Mac.

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `pywintypes.com_error: (-2147221005)` | Outlook no está instalado o no iniciado | Abrir Outlook antes de ejecutar |
| Adjunto no aparece | Ruta relativa o archivo no existe | Usar `os.path.abspath()` y verificar `os.path.exists()` |
| Imágenes no se ven | URL externa bloqueada por Outlook | Embeber imágenes como base64 en el HTML |
| Correo va a Borradores en vez de enviarse | `modo != "enviar"` o se llamó `mail.Save()` | Cambiar `modo` a `"enviar"` |
| Caracteres especiales cortados | Encoding incorrecto | Asegurar `<meta charset="UTF-8">` en el HTML |
