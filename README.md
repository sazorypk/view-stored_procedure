# view-stored_procedure
TelecomSys - Sistema de Gestión para Telecomunicaciones
1. Descripción general del proyecto
TelecomSys es un sistema de bases de datos relacional diseñado en MariaDB para administrar las operaciones centrales de una empresa de telecomunicaciones. El objetivo principal de este proyecto es gestionar de manera eficiente el ciclo de vida de los servicios ofrecidos a los clientes (Internet Fijo, Telefonía Móvil y Televisión).

La base de datos permite registrar nuevos usuarios (tanto personales como empresariales), crear y controlar la vigencia de los contratos, gestionar el inventario de equipos (módems, decodificadores) asignados a cada hogar, y llevar un registro detallado de las incidencias técnicas y la facturación mensual.

2. Estructura de los módulos implementados
La lógica de la base de datos se ha dividido mediante el uso de Procedimientos Almacenados (para la inserción y actualización de datos) y Vistas (para la consulta rápida de información consolidada).

Módulo de Gestión de Clientes y Contratos:

RegistrarNuevoCliente (Procedimiento): Automatiza la entrada de nuevos usuarios al sistema.

CrearContrato y ProcesarCambioPlan (Procedimientos): Manejan la vinculación del cliente con un plan específico y sus actualizaciones.

V_ClientesActivos (Vista): Permite visualizar rápidamente qué clientes tienen servicios vigentes.

Módulo de Inventario:

AsignarEquipoCliente (Procedimiento): Vincula físicamente un equipo del inventario con el contrato de un cliente.

V_EquiposAsignados (Vista): Muestra el hardware que está actualmente en la calle y a quién pertenece.

Módulo de Soporte Técnico:

RegistrarIncidenciaTecnica (Procedimiento): Abre un ticket de soporte asignando un técnico y el nodo afectado.

V_IncidenciasPendientes (Vista): Filtra los tickets que aún no han sido resueltos.

V_EstadisticasAverias (Vista): Agrupa las fallas por zona para identificar sectores problemáticos.

Módulo de Facturación:

V_FacturacionMensual (Vista): Resume los cobros generados y el estado de pago de cada cliente.

3. Instrucciones de uso
Para implementar esta base de datos en su entorno local, siga estos pasos:

Asegúrese de tener un servidor de bases de datos MariaDB o MySQL en ejecución (por ejemplo, a través de XAMPP, WAMP o directamente instalado).

Abra su cliente de SQL preferido (phpMyAdmin, DBeaver, HeidiSQL o la consola de comandos).

Asegúrese de haber creado la base de datos y las tablas principales previamente.

Copie el código que se encuentra en la sección "Script de la base de datos" de este documento.

Ejecute el script. Nota importante: El script utiliza la instrucción DELIMITER // para compilar correctamente los procedimientos almacenados sin interrupciones.

Para utilizar las vistas, ejecute consultas simples como: SELECT * FROM V_ClientesActivos;

Para utilizar los procedimientos, use el comando CALL, por ejemplo: CALL RegistrarNuevoCliente('Personal', 'Juan Perez', '112233', '1990-01-01', 'Calle 1', '300123', 'juan@email.com');

Tienes toda la razón, te entendí mal en el mensaje anterior. Pensé que solo querías el código suelto, pero necesitas la estructura completa del documento README.md con las cuatro partes exactas que te pidieron, y con el código limitado solo a las Vistas y Procedimientos.

Aquí tienes el texto completo, listo para que lo copies y lo pegues directamente en tu archivo README.md:

TelecomSys - Sistema de Gestión para Telecomunicaciones
1. Descripción general del proyecto
TelecomSys es un sistema de bases de datos relacional diseñado en MariaDB para administrar las operaciones centrales de una empresa de telecomunicaciones. El objetivo principal de este proyecto es gestionar de manera eficiente el ciclo de vida de los servicios ofrecidos a los clientes (Internet Fijo, Telefonía Móvil y Televisión).

La base de datos permite registrar nuevos usuarios (tanto personales como empresariales), crear y controlar la vigencia de los contratos, gestionar el inventario de equipos (módems, decodificadores) asignados a cada hogar, y llevar un registro detallado de las incidencias técnicas y la facturación mensual.

2. Estructura de los módulos implementados
La lógica de la base de datos se ha dividido mediante el uso de Procedimientos Almacenados (para la inserción y actualización de datos) y Vistas (para la consulta rápida de información consolidada).

Módulo de Gestión de Clientes y Contratos:

RegistrarNuevoCliente (Procedimiento): Automatiza la entrada de nuevos usuarios al sistema.

CrearContrato y ProcesarCambioPlan (Procedimientos): Manejan la vinculación del cliente con un plan específico y sus actualizaciones.

V_ClientesActivos (Vista): Permite visualizar rápidamente qué clientes tienen servicios vigentes.

Módulo de Inventario:

AsignarEquipoCliente (Procedimiento): Vincula físicamente un equipo del inventario con el contrato de un cliente.

V_EquiposAsignados (Vista): Muestra el hardware que está actualmente en la calle y a quién pertenece.

Módulo de Soporte Técnico:

RegistrarIncidenciaTecnica (Procedimiento): Abre un ticket de soporte asignando un técnico y el nodo afectado.

V_IncidenciasPendientes (Vista): Filtra los tickets que aún no han sido resueltos.

V_EstadisticasAverias (Vista): Agrupa las fallas por zona para identificar sectores problemáticos.

Módulo de Facturación:

V_FacturacionMensual (Vista): Resume los cobros generados y el estado de pago de cada cliente.

3. Instrucciones de uso
Para implementar esta base de datos en su entorno local, siga estos pasos:

Asegúrese de tener un servidor de bases de datos MariaDB o MySQL en ejecución (por ejemplo, a través de XAMPP, WAMP o directamente instalado).

Abra su cliente de SQL preferido (phpMyAdmin, DBeaver, HeidiSQL o la consola de comandos).

Asegúrese de haber creado la base de datos y las tablas principales previamente.

Copie el código que se encuentra en la sección "Script de la base de datos" de este documento.

Ejecute el script. Nota importante: El script utiliza la instrucción DELIMITER // para compilar correctamente los procedimientos almacenados sin interrupciones.

Para utilizar las vistas, ejecute consultas simples como: SELECT * FROM V_ClientesActivos;

Para utilizar los procedimientos, use el comando CALL, por ejemplo: CALL RegistrarNuevoCliente('Personal', 'Juan Perez', '112233', '1990-01-01', 'Calle 1', '300123', 'juan@email.com');

4. Script de la base de datos

-- stored procedure

DELIMITER //

-- 1. RegistrarNuevoCliente
CREATE PROCEDURE RegistrarNuevoCliente(
    tipo ENUM('Personal', 'Empresarial'),
    nombres VARCHAR(150),
    documento VARCHAR(20),
    fecha DATE,
    dir VARCHAR(255),
    tel VARCHAR(20),
    correo VARCHAR(100)
)
BEGIN
    INSERT INTO clientes (tipo_cliente, nombres_razon_social, documento_identidad_ruc, fecha_nac_constitucion, direccion, telefono_principal, correo_electronico, fecha_registro)
    VALUES (tipo, nombres, documento, fecha, dir, tel, correo, CURDATE());
END //

-- 2. CrearContrato
CREATE PROCEDURE CrearContrato(
    cliente_id INT,
    plan_id INT,
    meses INT,
    direccion VARCHAR(255),
    monto DECIMAL(10,2)
)
BEGIN
    INSERT INTO contratos (id_cliente, id_plan_servicio, fecha_firma, fecha_inicio, duracion_meses, direccion_instalacion, monto_mensual, estado_actual)
    VALUES (cliente_id, plan_id, CURDATE(), CURDATE(), meses, direccion, monto, 'Activo');
END //

-- 3. AsignarEquipoCliente
CREATE PROCEDURE AsignarEquipoCliente(
    contrato_id INT,
    equipo_id INT
)
BEGIN
    -- Actualizamos el equipo para que quede asignado
    UPDATE inventario_equipos SET estado_fisico = 'Asignado' WHERE id_equipo = equipo_id;
    
    -- Lo metemos en la tabla de contrato_equipos
    INSERT INTO contrato_equipos (id_contrato, id_equipo, fecha_entrega)
    VALUES (contrato_id, equipo_id, CURDATE());
END //

-- 4. RegistrarIncidenciaTecnica
CREATE PROCEDURE RegistrarIncidenciaTecnica(
    cliente INT,
    tecnico INT,
    contrato INT,
    antena INT,
    sintomas TEXT
)
BEGIN
    DECLARE num_ticket INT;
    
    -- Sacamos el ultimo ticket y le sumamos 1
    SELECT MAX(id_numero_ticket) + 1 INTO num_ticket FROM incidencias_tecnicas;

    INSERT INTO incidencias_tecnicas (id_numero_ticket, id_cliente, id_tecnico, id_contrato_afectado, id_antena_equipo, fecha_hora_reporte, sintomas_reportados, estado_resolucion)
    VALUES (num_ticket, cliente, tecnico, contrato, antena, NOW(), sintomas, 'Abierto');
END //

-- 5. ProcesarCambioPlan
CREATE PROCEDURE ProcesarCambioPlan(
    contrato_id INT,
    nuevo_plan INT
)
BEGIN
    DECLARE nueva_tarifa DECIMAL(10,2);
    
    -- Buscamos cuanto vale el plan nuevo
    SELECT tarifa_mensual INTO nueva_tarifa FROM plan_de_servicio WHERE id_plan_servicio = nuevo_plan;

    -- Actualizamos el contrato
    UPDATE contratos
    SET id_plan_servicio = nuevo_plan, monto_mensual = nueva_tarifa
    WHERE id_contrato = contrato_id;
END //

DELIMITER ;

SHOW PROCEDURE STATUS;

-- view

-- 1. V_ClientesActivos
CREATE VIEW V_ClientesActivos AS
SELECT c.id_cliente, c.nombres_razon_social, c.documento_identidad_ruc, c.telefono_principal, con.id_contrato, ps.nombre_comercial, con.direccion_instalacion
FROM clientes c
JOIN contratos con ON c.id_cliente = con.id_cliente
JOIN plan_de_servicio ps ON con.id_plan_servicio = ps.id_plan_servicio
WHERE con.estado_actual = 'Activo';

SELECT * FROM V_ClientesActivos;

-- 2. V_IncidenciasPendientes
CREATE VIEW V_IncidenciasPendientes AS
SELECT it.id_numero_ticket, c.nombres_razon_social, it.sintomas_reportados, it.fecha_hora_reporte, t.nombres_completos, it.estado_resolucion
FROM incidencias_tecnicas it
JOIN clientes c ON it.id_cliente = c.id_cliente
JOIN tecnicos_empleados t ON it.id_tecnico = t.id_tecnico
WHERE it.estado_resolucion = 'Abierto' OR it.estado_resolucion = 'En Proceso';

SELECT * FROM V_IncidenciasPendientes;

-- 3. V_EquiposAsignados
CREATE VIEW V_EquiposAsignados AS
SELECT ie.numero_serie, ie.tipo_equipo, ie.marca, ie.modelo, c.nombres_razon_social, ce.fecha_entrega, con.direccion_instalacion
FROM inventario_equipos ie
JOIN contrato_equipos ce ON ie.id_equipo = ce.id_equipo
JOIN contratos con ON ce.id_contrato = con.id_contrato
JOIN clientes c ON con.id_cliente = c.id_cliente
WHERE ie.estado_fisico = 'Asignado';

SELECT * FROM V_EquiposAsignados;

-- 4. V_FacturacionMensual
CREATE VIEW V_FacturacionMensual AS
SELECT f.periodo_facturado, c.nombres_razon_social, c.documento_identidad_ruc, f.cargos_fijos, f.cargos_variables, f.total_pagar, f.estado_pago
FROM facturas f
JOIN clientes c ON f.id_cliente = c.id_cliente;

SELECT * FROM V_FacturacionMensual;

-- 5. V_EstadisticasAverias
CREATE VIEW V_EstadisticasAverias AS
SELECT a.ubicacion, COUNT(it.id_incidencias_tecnicas) AS total_averias,
SUM(CASE WHEN it.estado_resolucion = 'Resuelto' THEN 1 ELSE 0 END) AS resueltas,
SUM(CASE WHEN it.estado_resolucion = 'Abierto' OR it.estado_resolucion = 'En Proceso' THEN 1 ELSE 0 END) AS pendientes
FROM incidencias_tecnicas it
JOIN antenas_equipos_de_red a ON it.id_antena_equipo = a.id_antena_equipo
GROUP BY a.ubicacion;

SELECT * FROM V_EstadisticasAverias;
