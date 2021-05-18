El programa está pensado para gestionar gastos que ha tenido el usuario durante: semana, etc...

En Versión 0.1
En Intrface de programa sale el menú con crear cuenta. Programa pide al usuario Nombre y Edad para crear Email y Password. El Password se genera por usuario con un mínimo de 1 letra en minúscula y/o mayúscula, y cifras. 

Estructura de Versión 0.1.
Clases con sus métodos: Init, Controller, Menu, User, UserCreation, Login.

* Clase Init llama a clase a Controller - AppStarting;
* Clase Controller - methodo de controller para convalidar el usuario;
* Clase User - se crea el objeto usuario con sus atributos: name, age, password, email, userName;
* Clase UserCreation vamos a pedir los datos por consola al usuario;

* Clase Login (){:
(1) Scan or read user name and password (2) Consult Arraylist if userColeName y userConsolePassword if "avaliable" or "Not avaliable" in the database (Arraylist) with "while" or "bucle" (3) If avaliable, UserName and Password will be sent to Class UserCreation for processing opening of new account. If "Not avaliable" userName and Password will be sent to Class UserAccount for further processing.
}
- Defined By Kingsley Ogieva - 



![Diagrama V0.1](https://drive.google.com/file/d/1bKEQFxOOeDaBEpVOQ1iNgEyXJSV1RME-/view?usp=sharing)
  



