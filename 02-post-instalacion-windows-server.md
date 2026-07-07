# 02 - Post-instalación

## Guest Additions
Se instalaron las VirtualBox Guest Additions para habilitar:
- Resolución de pantalla dinámica
- Portapapeles compartido entre host y VM
- Mejor rendimiento gráfico

## Actualizaciones del sistema
Se aplicaron todas las actualizaciones disponibles mediante
Windows Update para garantizar que el sistema está parcheado
antes de configurar los roles de servidor.

## Rastreador de eventos de apagado
Windows Server registra el motivo de cada apagado o reinicio.
Esto es importante en entornos de producción para mantener
un registro de cambios en el servidor, con Alt+F4 tendremos acceso.

## Cambio de nombre del servidor

| Campo | Valor |
| ------- | ------- |
| Nombre del equipo | AD01 |
| Descripción | Administrador principal |

Cambiar el nombre del servidor antes de instalar Active Directory 
es importante. Una vez promovido a Domain Controller, cambiar el nombre 
requiere pasos adicionales y puede causar problemas en el dominio.

## Capturas
![Instalación Guest Additions](photos_AD/windows_server_08.png) 
![Instalación Guest Additions 2.0](photos_AD/windows_server_09.png)
![Windows Update](photos_AD/windows_server_12.png)
![Rastreador de apagado](photos_AD/windows_server_11.png)
![Cambio de nombre del servidor](photos_AD/windows_server_29.png)

## ✅ ¿Qué hemos conseguido?

- Configuración inicial del servidor completada
- Sistema actualizado y listo para roles de servidor
- Preparado para la instalación de Active Directory Domain Services

---

## ➡️ Siguiente paso

