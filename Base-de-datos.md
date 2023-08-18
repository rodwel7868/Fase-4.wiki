create database empleados;
use empleados;
show full tables;
create table emplead(
id int not null auto_increment primary key,
nEmpleado int (20),
nombres nvarchar(50),
apellidos nvarchar(50),
cantidad int (10)
);

/*insertar*/
insert into emplea(fecha, nEmpleado, nombres, apellidos, cantidad) value ("12/08/2023", "32428778", "Rodolfo", "Rodriguez Martinez", "1"); 

/*Mostrar*/
select * from emplead;

/*Actualizar*/
UPDATE emplea SET Emplea.fecha = "12/08/2023", Emplea.nEmpleado = "32490898", Emplea.nombres = "Carlos", Emplea.apellidos= "Garza Lopez", Emplea.cantidad = "1" WHERE Emplea.id=6;

/*Eliminar*/
DELETE FROM emplea where emplea.id=1;