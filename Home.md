# Aplicación de registro y seguimiento de reclamos

Mi nombre es  Drako David Salazar Torres y estoy encargado de realizar la aplicación de registro y seguimiento de reclamos de lo cual va a tratar mi proyecto final de semestre . Esta aplicación es un software de gestión empresarial diseñado para centralizar y optimizar el proceso de atención de reclamos. Permite que los clientes registren sus inconvenientes de forma sencilla, que el personal  interno los atienda de manera organizada y priorizada, y que la administración tenga visibilidad total del proceso mediante reportes analítica avanzada.

El sistema esta construido con enfoque en usabilidad, seguridad, trazabilidad y cumplimento normativo, garantizando que cada reclamo sea tratado con profesionalismo y que todos los datos personales sean protegidos conforme a la legislación vigente 

# 1.Introduccion
**Propósito del documento**

Este documento presenta la especificación de requisitos de software para la Aplicación de Registro y Seguimiento de Reclamos. Su objetivo es establecer de forma clara, concreta y especifica las funcionalidades, características y restricciones del sistema para guiar el proceso de diseño, desarrollo y evaluación.

**Alcance del proyecto**
Se desarrollara una aplicación de escritorio y/o web con las siguientes capacidades.

* Registro completo de reclamos con evidencias digitales

* Clasificación y asignación automática de casos

* Seguimiento en tiempo real del estado de reclamos

* Comunicación bidireccional usuario-gestor mediante notificaciones 

* Generación de reportes y métricas de gestión 

* Gestión de usuarios con roles diferenciados 

* Auditoria completa y cumplimiento de normativas de privacidad 

# 2. Descripción General

**Visión del Producto**

La Aplicación de Registro y Seguimiento de Reclamos es una solución integral que transforma el caótico proceso manual de atención de reclamos en un sistema organizado, transparente y eficiente.

**Antes (Sin Sistema):**

* Reclamos por teléfono, email o presencial sin registro centralizado

* Información dispersa en múltiples documentos

* Imposible hacer seguimiento consistente

* Sin métricas de desempeño

* Riesgo de pérdida de información

**Después (Con Sistema):**

* Registro centralizado de todos los reclamos

* Acceso en tiempo real al estado de cada caso

* Asignación automática y equitativa entre gestores

* Análisis de tendencias y mejora continua

* Cumplimiento normativo garantizado

**Funciones Principales**

El sistema proporciona capacidades en tres dimensiones:

Para Usuarios Finales (Clientes):

* Registrar reclamos con información completa y evidencias

* Obtener número de rastreo único e inmediato

* Consultar estado en cualquier momento sin contraseña

* Recibir notificaciones de cambios y actualizaciones

* Comunicarse de forma segura con el gestor asignado

**Para Gestores (Personal de Atención):**

* Recibir reclamos asignados automáticamente según especialidad

* Acceder a información completa del caso (evidencias, historial)

* Actualizar estado y agregar comentarios

* Solicitar información adicional al usuario

* Escalar casos que lo requieran

* Ver métricas personales de desempeño

**Para Administradores (Supervisores/Directivos):**

* Supervisar todos los reclamos del sistema

* Gestionar usuarios, roles y permisos

* Configurar categorías, prioridades y tiempos de respuesta

* Generar reportes ejecutivos y analítica

* Acceder a auditoría completa del sistema

* Garantizar respaldos y recuperación de datos

# 3. Requisitos Internos y Externos

**Requisitos Externos**

Servicio de Correo (SMTP)

* Enviar confirmaciones y notificaciones a clientes y personal

* Proveedor: SendGrid, Gmail, Amazon SES, u otro

* Almacenamiento de Archivos

* Guardar archivos adjuntos (fotos, documentos)

* Proveedor: AWS S3, Google Cloud, u otro (opcional)

* Servicio de SMS (Futuro)

* Notificaciones urgentes por mensaje de texto

**Requisitos Internos**

Datos de Clientes

* Información de contacto (nombre, correo, teléfono)

* Puede importarse de sistema anterior si existe

* Tipos de Reclamos

* Categorías definidas por la empresa (producto, servicio, atención, etc.)

* Configuradas por el administrador

* Tiempos de Respuesta (SLA)

* Tiempo máximo para atender cada tipo de reclamo

* Definidos por política de la empresa

* Personal Disponible

* Gestores registrados con especialidades

* Gestionados por administrador

* Políticas de Privacidad

* Normas para protección de datos personales

* Cumplimiento de Ley 1581 (Habeas Data)

# 4. Características del Sistema

**Interfaz de Usuario**

* Interfaz web responsive que se adapta a diferentes dispositivos

* Acceso mediante navegador sin instalación adicional

* Diseño intuitivo con navegación clara

* Secciones diferenciadas según el rol del usuario

* Gestión de Usuarios y Roles
* Sistema de autenticación con usuario y contraseña

* Tres roles principales: Cliente, Gestor, Administrador

* Cada rol tiene acceso a funcionalidades específicas

* Recuperación de contraseña mediante correo electrónico

* Registro y Seguimiento de Reclamos

* Formulario de registro con validación de campos

* Generación automática de número único para cada reclamo

* Posibilidad de adjuntar evidencias (fotos, documentos)

* Consulta de estado en tiempo real mediante número de reclamo

* Asignación y Gestión

* Clasificación automática de reclamos por prioridad

* Asignación automática a gestores especializados

* Visualización de reclamos en tablero (Kanban)

* Reasignación manual si es necesario

**Notificaciones y Comunicación**

* Notificaciones automáticas por correo electrónico

* Alertas sobre cambios de estado

* Historial de comunicaciones entre cliente y gestor

* Registro de todas las acciones realizadas

**Reportes y Análisis**

* Generación de reportes con gráficos

* Filtros por fecha, tipo, estado y responsable

* Exportación a formato PDF y Excel

* Métricas de desempeño del sistema

**Administración del Sistema**

* Panel de configuración para administradores

* Gestión de categorías y tipos de reclamos

* Configuración de tiempos de respuesta

* Respaldos automáticos de datos

**Seguridad**

* Cifrado de datos sensibles

* Control de acceso basado en roles

* Registro de auditoría de todas las acciones

* Cumplimiento de normativa de protección de datos

# 5. Requisitos No Funcionales

* El sistema debe responder en máximo 3 segundos.

* El sistema debe estar disponible el 99.5% del tiempo.

* Los datos deben estar protegidos con cifrado.

* El sistema debe hacer respaldos automáticos diarios.

* El sistema debe funcionar en navegadores comunes.

* El sistema debe funcionar en computadora y celular.

* La interfaz debe ser fácil de usar.

* El sistema debe guardar registro de acciones.

* El sistema debe recuperar datos si falla.

* El sistema debe cumplir leyes de protección de datos.


