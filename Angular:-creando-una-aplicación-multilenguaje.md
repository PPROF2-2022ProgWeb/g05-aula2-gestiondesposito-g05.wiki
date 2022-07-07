


## Primer Paso: Agregar las librería ngx-translate a Angular

Dentro de la carpeta del proyecto de Angular, abro la terminal y ejecuto el comando  **npm i @ngx-translate/core --save**

![image](https://user-images.githubusercontent.com/63177312/177859291-46ec6dee-d406-453b-adcb-685c038f5e86.png)

Verifico la modificación de los jacson en el IDE

![image](https://user-images.githubusercontent.com/63177312/177859487-6107c2d5-8344-4858-bdfd-ebe825e91caa.png)

### instalo la siguiente librería

Con el comando  **npm i @ngx-translate/http-loader --save**

![image](https://user-images.githubusercontent.com/63177312/177861682-a69b9354-f1cd-4be4-9ae9-312f57af1518.png)


## Segundo Paso: Declararla en el App Module

![image](https://user-images.githubusercontent.com/63177312/177860366-1f1b9840-ace9-4649-b19a-69e38d3ec867.png)

Importamos estas tres librerías

**import { TranslateLoader, TranslateModule } from '@ngx-translate/core';**
**import { TranslateHttpLoader } from '@ngx-translate/http-loader';**
**import { HttpClient, HttpClientModule } from '@angular/common/http';**

![image](https://user-images.githubusercontent.com/63177312/177861936-4f5d118e-d059-498a-ba1d-8ef31fcdd3ac.png)

## Tercer Paso: Crear una Función de soporte 

//AOT Sopoerte de compilacion

export function httpTranslateLoader(http:HttpClient) {
  return new TranslateHttpLoader(http);
  
}

![image](https://user-images.githubusercontent.com/63177312/177863497-ec2b9728-2341-4bba-8270-f17d0f0ab97a.png)





