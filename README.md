# TI3062-15 | Sistema de Gestión de Seguridad Cloud

## Información académica
- Autor: Matías Javier Olivares Cordero
- Institución: INACAP La Serena
- Asignatura: TI3062
- Docente: Daniel Ruz Moreno
- Evaluación: Proyecto Integrador de Seguridad en Infraestructura Cloud y Redes
- Número de lista: 15

## Descripción

Sistema web de gestión y automatización que permite planificar,
documentar y validar una infraestructura segura en AWS Academy,
generando automáticamente un documento técnico en PDF.

## Caso empresarial

TMO Olivares utiliza MotorSecure, una aplicación web
desarrollada con Django y MariaDB para gestionar clientes,
vehículos y órdenes de trabajo.

## Infraestructura

- AWS EC2 con Ubuntu Server 24.04 LTS.
- VPC con subred pública y privada.
- Django, Gunicorn, Nginx y MariaDB.
- Security Groups y firewall UFW.
- SSH seguro mediante bastión.
- Autenticación multifactor TOTP.
- Cifrado LUKS y auditoría Auditd.
- Respaldos automatizados y snapshots.
- Controles NIST SP 800-53 Rev. 5.

## Publicación

URL publicada del gestor: https://ti3062-15-15v.pages.dev

## Instrucciones de uso

1. Abrir el sistema de gestión.
2. En un navegador nuevo o sin datos del proyecto, el gestor carga automáticamente `data/proyecto-15.json`. Si la carga falla, utiliza **Importar JSON**.
3. Consultar o modificar los módulos del proyecto.
4. Registrar configuraciones y pruebas.
5. Exportar los datos en formato JSON.
6. Generar el documento técnico en PDF desde el sistema.

## Persistencia y actualización de los datos publicados

- La copia publicada se carga automáticamente cuando el navegador no tiene datos del proyecto.
- Si el navegador contiene datos editados, se conservan y no se sobrescriben con la copia publicada.
- Los cambios se guardan en IndexedDB; no se sincronizan entre navegadores.
- Para actualizar la copia pública, exporta el JSON, revisa que no contenga información sensible, reemplaza `data/proyecto-15.json` en el repositorio y publica los cambios mediante Git.
- En un navegador con datos guardados, puedes actualizar manualmente mediante **Importar JSON**. Exporta una copia local antes de reemplazarla.
- Para probar la carga inicial, abre el sitio publicado en una ventana de incógnito o en un perfil nuevo.
- Abre el gestor mediante HTTP/HTTPS (Cloudflare Pages o un servidor local), no directamente como archivo `file://`, para permitir la carga automática.

## Tecnologías del gestor

HTML, CSS, JavaScript, IndexedDB y JSON.

## Seguridad

El repositorio no debe contener contraseñas, llaves privadas,
secretos MFA ni credenciales de acceso a AWS.

