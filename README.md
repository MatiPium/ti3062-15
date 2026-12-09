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

Atacama MotorService utiliza MotorSecure, una aplicación web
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
2. Importar el archivo data/proyecto-15.json cuando esté disponible.
3. Consultar o modificar los módulos del proyecto.
4. Registrar configuraciones y pruebas.
5. Exportar los datos en formato JSON.
6. Generar el documento técnico en PDF desde el sistema.

## Tecnologías del gestor

HTML, CSS y JavaScript.

## Seguridad

El repositorio no debe contener contraseñas, llaves privadas,
secretos MFA ni credenciales de acceso a AWS.

