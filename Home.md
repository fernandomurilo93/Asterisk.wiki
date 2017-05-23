-------- INSTALACION DE ASTERISK CON SOPORTE PARA LDAP -----------------------------------------------

Moverse a la carpeta de asterisk

Moverse al directorio: cd contrib/scripts

Instalar todas las dependencias necesarias
ejecutar: ./install_prereq install

ldconfig -v?

Regresar al directorio donde se encuentra asterisk
asterisk-14.4.1/

./configure

make menuconfig
Verificar que el modulo de ldap este seleccionado. Dirigirse a la opcion Resource Modules, verificar que el modulo res_config_ldap este seleccionado.
Guardar y salir

make

make install

make samples
Instalando todos los archivos de configuracion y ejemplos de asterisk

make config

Iniciar el servicio de asterisk
service asterisk start

------------ CONFIGURACION DE ASTERISK PARA SOPORTE DE LDAP --------------------------------------------------------

Agregar en /etc/asterisk/modules.conf
preload => res_config_ldap.so

Ir al archivo /etc/asterisk/extconfig.conf y añadir la linea:
sippeers => ldap,"ou=empleados,ou=usuarios,dc=dominio,dc=com",sip

Ir al archivo /etc/asterisk/res_ldap.conf y modificar los siguientes elementos:
host=localhost                      ; LDAP host 
port=389
protocol=3                          ; Version of the LDAP protocol to use; default is 3.
basedn=dc=dominio,dc=com            ; Base DN

name = uid
;md5secret = AstAccountRealmedPassword ;(Esta comentada) ; Must be an MD5 hash. Field value can start with
                                                         ; {md5} but it is not required.
                                                         ; Generate the password via the md5sum command, e.g.
                                                         ; echo "my_password" | md5sum
secret = AstAccountSecret ;El secreto aparecera en texto plano




; *********************************************************************************
; NOTE: res_ldap.conf should be chmod 600 because it contains the plain-text LDAP
;       password to an account with WRITE access to the asterisk configuration.
; *********************************************************************************






------------ CONFIGURACION DE LDAP PARA SOPORTE DE ASTERISK --------------------------------------------------------

Copiar los asterisk.ldap-schema y asterisk.ldif de la carpeta de asterisk en asterisk-14.4.1/contrib/scripts/ hacia la ruta de ldap /etc/ldap/schema

Agregar el archivo ldif a ldap:
ldapadd -D "cn=admin,dc=dominio,dc=com" -W -h localhost -x -f /etc/ldap/schema/asterisk.ldif

Ingresar la contraseña de ldap para el usuario admin

Conectarse a ldap con jxplorer verificar en el arbol que los elementos de asterisk efectivamente han sido añadidos


------------- COMPROBANDO QUE ASTERISK ESTA CONECTADO A LDAP ---------------------------------------------------------


realtime show ldap status 

