
## GIT SSH

Creando mis llaves publicas y privadas una vez hecho esto te pedira passphrase y una ruta donde se gurdara la llave que es recomendable pero para este caso solo dale por modo defecto "presiona enter"

```bash
  ssh-keygen -t rsa -b 4096 -C micorreo@.example.com
```

Comprobamos que este activo el servidor ssh de caso contrario puede que solo debas activarlo en **servicios**

```bash
  eval "$(ssh-agent -s)"
```
![Interfaz de Registro](https://i.ibb.co/TKQ1MfM/image.png)


Por defecto las llaves se crear en una carpeta oculta en el **home**

```bash
  cd ~/.ssh/ && ls -l
```
![Llaves](https://i.ibb.co/pQfWRjd/image.png)

Ahora para visualizar el contenido, lo podemos hacer con el comando cat, aunque hay mejores maneras de hacerlo

**Ojo 👁️** con esto no debes mostrarle a nadie tu llave primaria es decir el archivo **id_rsa** solo puedes mostrar y enviar el archivo **id_rsa.pub**

luego deberas de copiar todos los caracteres exepto el comando y enviarselo al dueño del repositorio.
```bash
  cat id_rsa.pub
```
![Llave publica](https://i.ibb.co/NW6165h/image.png)

Ahora solo deberás de añadir la llave primaria a tu servidor.
```bash
  ssh-add ~/.ssh/id_rsa
```

Ahora ve a una carpeta donde desarrollaras el proyecto e inicia el control de versiones
```bash
  git init
```

Configura tu perfil de git 

NAME:
```bash
  git config --global user.name "EderLG2020"
```
EMAIL: 
```bash
   git config --global user.email EderLG2020@example.com
```
 
Cambiando el nombre de la rama master por main esto ya que en la plataforma de github se cambio de **master** a **main** 
```bash
   git branch -m master main
```

Añadiendo la rama origin para el control del repositorio 
```bash
  git remote add origin git@github.com:EderLG2020/IBCARSELL.git
```

Ahora tenemos que fusionar con el repositorio, el siguiente comando es una forzosa de realizarlo

```bash
  git pull origin main --allow-unrelated-histories
```

Ahora si!!! edita cualquier archivo y hasle un commit para ello degita los dos siguientes comandos

```bash
  git add .
``` 

```bash
  git commit -m "Mi commit xd"
```

subiendo a mi rama main
```bash
  git push origin main
```



## Para el creador del repositorio
Para Agregar a llave publica deberas de ir a configuracion de la cuenta **Settings**
![Llave publica](https://i.ibb.co/bW1LQ1H/image.png)

Para Agregar a llave publica deberas de ir a configuracion de la cuenta **Settings**
![Llave publica](https://i.ibb.co/yXYZqhn/image.png)
