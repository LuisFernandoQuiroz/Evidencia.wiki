Las clases utilizadas en el proyecto fueron: 
- "Evidence" la cual contiene el main() del programa y el constructor de la ventana para tener acceso al resto del programa. Ademas, crea un CSV y HashMap conteniendo usuarios autorizados para ingresar en el caso de que no exista un archivo de texto llamado "users.txt". Por su defecto cuando se cree el CSV o ya exista uno con el nombre mencionado se leera los contenidos y se introducen en el HashMap de usuarios autorizados. Al ingresar el key y value apropiados se cierra la ventana y se dirige a la clase "LoggedIn".

- "LoggedIn" en la cual se crea una ventana con 3 opciones dar de lata doctores, pacientes, o citas. En cuanto se escoga una opcion se abre una nueva ventana sin cerrar la actual y se dirige a la clase "SystemActions".

- "SystemActions" es una clase que contiene metodos que contruyen ventanas dependiendo de que opcion se escogio en "LoggedIn". Las ventanas abiertas tienen el mismo formato pero cada una dirige a distintos punto de archivos CSVs que se crean al abrirlas. Es decir, al abrir la ventana de dar de alta doctores, se busca el archivo "doctors.txt" si no se encuentra se crea un nuevo archivo con ese nombre y se lee. El usuario puede ingresar datos relevantes a la opcion escogida los cuales seran guardados en un HashMap, en el caso de pacientes, o ArrayLists, en el caso de doctores y citas, y seran agregados a el CSV apropiado.

- "AccessCSVs" es la clase que realiza todo lo relacionado con los listados y CSVs. Es la clase a la cual toda otra clase dirige cuando se ingresa algun valor. Ademas crea, lee, y le agrega lo ingresado a los archivos CSV, ArrayLists, y HashMaps.

La construccion de cada una de las ventanas utiliza JFrames, JLabels, JTextFields, JPasswordFields, y JButtons cuyos parametros son la mayoria del codigo en las clases "Evidence", "LoggedIn", y "SystemActions". Debido al mismo formato en las tres opciones (doctores, pacientes, y citas) la diferencia entre cada uno es a que metodo en "AccessCSVs" dirige el JButton la informacion ingresada en los JTextFields.

La creacion de archivos por "AccessCSVs" esta determinada por un "Files.notExist()" en un argumento if para solo crear los archivos si no se encuentra el archivo seleccionado. Leer el archivo ocurre si el archivo existe o apenas a sido creado. El archivo "users.txt" utilizado para determinado quien es un adminstrador o usuario capaz de ingresar al sistema es creado con usaurios predeterminados en el caso de no existir ya el archivo. Si se quiere tener distintos usuarios simplemente se abre el archivo, se ingresan usuarios en el formato correcto, se guarda, y se vuelve a abrir el programa.

Diagrama de flujo de uso:
![Blank diagram (9)](https://user-images.githubusercontent.com/126516213/227629676-a7a68590-88de-4896-8ede-45b7c4a0e88b.png)
