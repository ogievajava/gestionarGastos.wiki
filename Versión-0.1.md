El programa está pensado para gestionar gastos que ha tenido el usuario durante: semana, etc...

En Versión 0.1
En Intrface de programa sale el menú con crear cuenta. Programa pide al usuario Nombre y Edad para crear Email y Password. El Password se genera por usuario con un mínimo de 1 letra en minúscula y/o mayúscula, y cifras. 

Estructura de Versión 0.1.
Clases con sus métodos: Init, Controller, Menu, User, UserCreation, Login.

* Clase Init llama a clase a Controller - AppStarting;
* Clase Controller - methodo de controller para convalidar el usuario;
* Clase User - se crea el objeto usuario con sus atributos: name, age, password, email, userName;
* Clase UserCreation vamos a pedir los datos por consola al usuario;
* Clase Login: Escanee o lea el nombre de usuario y la contraseña. Consulte Arraylist si userColeName y userConsolePassword es "disponible" o "No disponible"  con "while" o "bucle". Si NO están disponibles, el nombre de usuario y la contraseña se enviarán a Class UserCreation para procesar la apertura de una nueva cuenta. Si estan "disponible", el nombre de usuario y la contraseña se enviarán a Class UserAccount para su posterior procesamiento.




![Diagrama V0.1](https://drive.google.com/file/d/1bKEQFxOOeDaBEpVOQ1iNgEyXJSV1RME-/view?usp=sharing)
  



