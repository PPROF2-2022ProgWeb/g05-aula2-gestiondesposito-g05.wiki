


## Paso 1: Agregar las librería ngx-translate a Angular

Dentro de la carpeta del proyecto de Angular, abro la terminal y ejecuto el comando  **npm i @ngx-translate/core --save**

![image](https://user-images.githubusercontent.com/63177312/177859291-46ec6dee-d406-453b-adcb-685c038f5e86.png)

Verifico la modificación de los jacson en el IDE

![image](https://user-images.githubusercontent.com/63177312/177859487-6107c2d5-8344-4858-bdfd-ebe825e91caa.png)

### instalo la siguiente librería

Con el comando  **npm i @ngx-translate/http-loader --save**

![image](https://user-images.githubusercontent.com/63177312/177861682-a69b9354-f1cd-4be4-9ae9-312f57af1518.png)


## Paso 2: Declararla en el App Module

![image](https://user-images.githubusercontent.com/63177312/177860366-1f1b9840-ace9-4649-b19a-69e38d3ec867.png)

Importamos estas tres librerías

**import { TranslateLoader, TranslateModule } from '@ngx-translate/core';**
**import { TranslateHttpLoader } from '@ngx-translate/http-loader';**
**import { HttpClient, HttpClientModule } from '@angular/common/http';**

![image](https://user-images.githubusercontent.com/63177312/177861936-4f5d118e-d059-498a-ba1d-8ef31fcdd3ac.png)

## Paso 3: Crear una Función de soporte 

//AOT Sopoerte de compilacion

export function httpTranslateLoader(http:HttpClient) {
  return new TranslateHttpLoader(http);
  
}

![image](https://user-images.githubusercontent.com/63177312/177863497-ec2b9728-2341-4bba-8270-f17d0f0ab97a.png)


## Paso 4: introducir los Import

  imports: [
    BrowserModule,
    AppRoutingModule,
    HttpClientModule,
    TranslateModule.forRoot({
      loader: {
        provide: TranslateLoader,
        useFactory: httpTranslateLoader,
        deps: [HttpClient]
      }
    })
  ],

![image](https://user-images.githubusercontent.com/63177312/177864146-97ecf189-2d88-4efa-aaa4-1cb194ac1866.png)

## Paso 5: crear una carpeta dentro de **assets** con el nombre **i18n** y los archivos con los idiomas que necesites traducir

![image](https://user-images.githubusercontent.com/63177312/177864679-28ba3312-b8aa-40e3-a431-a579f66ed7c4.png)

## Paso 6: En cada archivo introducir un objeto Json en cada archivo con su traducción correspondiente

* em.json

{
    "Idioma":"Title",
    "TextoIdioma":"English"
}

![image](https://user-images.githubusercontent.com/63177312/177865511-c42419aa-a3ce-43b2-a37d-fe55f6cc3125.png)


es.json

{
    "Idioma":"Título",
    "TextoIdioma":"Español"
}

![image](https://user-images.githubusercontent.com/63177312/177865545-bb82f46f-90de-4add-be86-5f6a04a7dab7.png)


## Paso 7: Implementar los servicios

ir a los componentes y cargamos la libreria y el contrucytor

libreia

import { TranslateService } from '@ngx-translate/core';

constructor

 constructor(
    public translate: TranslateService
  ) {
    translate.addLangs(['en', 'es']);
    const lang = translate.getBrowserLang()
    if( (lang !== 'es') && ( lang !== 'en') ){
      translate.setDefaultLang('en');
    }
  }

![image](https://user-images.githubusercontent.com/63177312/177866792-39936f8b-aee0-4963-bde9-407a5a46363f.png)

## Paso 8: Agregando cambio de idioma
dentro del nava agrego el siguiente codigo

  <span class="form-inline">
    <select
        class="form-control"
        #selectedLang
        (change)="switchLang(selectedLang.value)">
      <option *ngFor="let language of translate.getLangs()"
        [value]="language"
        [selected]="language === translate.currentLang">
        {{ language }}
      </option>
    </select>
  </span>

![image](https://user-images.githubusercontent.com/63177312/177909101-2e806361-1ef1-48f3-8b96-359478a13845.png)

## Paso 9: Diccionario de datos

### En español:

![image](https://user-images.githubusercontent.com/63177312/177920365-e9bc01d0-bd33-448a-816c-5afbd9249573.png)

### En Ingles:

![image](https://user-images.githubusercontent.com/63177312/177920434-4e5eb0d4-5e3d-4c9b-a722-2bef0dd5fc21.png)

### En Html:

![image](https://user-images.githubusercontent.com/63177312/177920475-69e2d5bc-fb84-4f2b-87d7-90d76db4f657.png)




