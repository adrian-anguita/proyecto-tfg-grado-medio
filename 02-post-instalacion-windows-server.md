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
requiere pasos adicionales y puede causar inconsistencias en el dominio.
Es una buena práctica realizarlo antes de instalar cualquier rol.

La nomenclatura sigue el estándar empresarial: función (AD) + número
de instancia (01). En un entorno real con múltiples servidores, esta
nomenclatura permite identificar rápidamente cada máquina y su función
en la red.

## Configuración de zona horaria
Kerberos, el protocolo de autenticación que usa Active Directory,
es extremadamente sensible a las diferencias horarias entre máquinas. 
Si hay más de **5 minutos de diferencia** entre el servidor y cualquier
cliente del mundo, Kerberos rechaza la autenticación y los usuarios no
podrán iniciar sesión.

En un entorno con múltiples servidores y clientes, todos deben estar 
sincronizados con la misma zona horaria y fuente de tiempo. El 
Domain Controller actúa como servidor NTP para el resto de máquinas 
del dominio. 

## Opciones de energía
Se revisó la configuración de energía del sistema para garantizar un 
funcionamiento continuo del servidor. Un servidor debe estar disponible 
24/7. Windows Server, a diferencia de Windows de escritorio, elimina la 
opción de suspensión por diseño, ya que un servidor nunca debe suspenderse. 

En entornos de producción con cargas elevadas, puede optarse por el plan 
**Alto rendimiento** para priorizar el rendimiento sobre el ahorro de energía. 
En mi caso y para este proyecto lo mantendré predeterminado, ya que ofrece 
un equilibrio adecuado entre rendimiento y consumo.

## Capturas
![Instalación Guest Additions](photos_AD/windows_server_08.png) 
![Instalación Guest Additions 2.0](photos_AD/windows_server_09.png)
![Windows Update](photos_AD/windows_server_12.png)
![Rastreador de apagado](photos_AD/windows_server_11.png)
![Cambio de nombre del servidor](photos_AD/windows_server_29.png)
![Cambio de zona horaria](photos_AD/windows_server_30.png) 
![Opcion de energía](photos_AD/windows_server_31.png)

## ✅ ¿Qué hemos conseguido?

- Servidor preparado con las Guest Additions instaladas para mejor rendimiento
- Sistema actualizado con los últimos parches de seguridad de Windows Update
- Nombre del servidor cambiado a **AD01** siguiendo nomenclatura empresarial
- Cambio de zona horaria para sincronización correcta
- Plan de energía revisado para garantizar disponibilidad continua

---

## ➡️ Siguiente paso

[03 - Configuración de red](./03-configuracion-red.md)
