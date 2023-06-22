Supongamos que nuestro plugin acepta en su método constructor uno o varios parámetros que necesita usar internamente, o en su vista/template. Por ejemplo, que muestre en un selector html una serie de escalas pasadas al plugin:

```javascript
var myPlugin = new M.plugin.miplugin({
      "escalas": [{
          "valor": "1250000",
          "numero": "1.000.000"
        }, {
          "valor": "1000000",
          "numero": "800.000"
        }, {
          "valor": "625000",
          "numero": "500.000"
        }]
      });
```  
Los parámetros que recibe están en formato **json**. En este caso, consiste en un array 'escalas' de tuplas 'valor/numero'. En el método constructor del plugin, necesitamos por tanto declarar este parámetro, que podremos guardar en el atributo correspondiente:  

```javascript  
// facade/js/miplugin.js
constructor(params) {
   super();
   this.escalas_ = params.escalas;
});

addTo(map) {
   // Pasamos el parametro al control
   let miControl = new M.control.mipluginControl(this.escalas_);
...

``` 
```javascript  
// facade/js/mipluginControl.js
constructor(scales) 
{
...
     this.escalas_ = scales;
...
``` 
Y en el método **createView** del control, que es cuando se procesa el template, se le pueden pasar los parámetros a través de la propiedad _**vars**_, que son accedidos mediante notación Handlebars.  

```javascript 
// facade/js/mipluginControl.js
createView(map) 
{
    let this_ = this;    
    let promise = new Promise(function(success, fail) 
   {
        M.template.compile('miplugin.html', {
               'vars': {'escalas':this_.escalas_}
            }).then(function(html) {
                   this_.addEvents(html);
                   success(html);
                });   
    });
    return promise;
}
```  
> :bulb: <a> Estamos lanzando la compilación de la plantilla como **_Promise_** ya que queremos [asociar eventos]() a la misma, y para ello debemos esperar a que esté compilada. </a>  

De esta manera, en la propia plantilla podremos acceder al parámetro tratándolo como el objeto json que es. En este caso, queremos que un selector html contenga una opción de selección 'option' por cada posible escala que ha recibido el constructor:
```html
<!--template/miplugin.html-->
<div class="m-scaleSelector-container" id="miplugin-container">
	<div>Escala = 1 :
		<select id="SelectEscala" class="m-scaleSelector-select">
            {{#each escalas}}
            <option value="{{valor}}">{{numero}}</option>
            {{/each}}
         </select>
	</div>   
</div>
```
En la plantilla podemos usar semántica [handlebars](http://handlebarsjs.com/).  

### Parámetros asíncronos

Puede que los parámetros con los que queramos inicializar la interfaz del plugin procedan de una fuente asíncrona, por lo que hasta que no tengamos la respuesta de dicha fuente, no podemos realizar la compilación de la plantilla.  

En el siguiente ejemplo, lanzamos una llamada a una url externa que nos devuelve un json que contiene la información necesaria para nuestro template:  

```javascript 
// facade/js/mipluginControl.js
// Definimos un metodo axiliar que devuelve un Promise con 
// la respuesta de la url
getUrl() {
     const urlPromise_ = new Promise((success, fail) => {
      // Usamos un control de timeout opcional
      setTimeout(() => {
        const err = new Error('CONNECTION TIMEOUT');
        fail(err);
      }, 3000);
      // Realizamos la llamada. En este ejemplo, la variable 
      // this.url_ contiene la url a la que conectarnos, y la 
      // respuesta será un json
      M.remote.get(this.url_).then((response) => {
        let respuesta = {};
        try {
          respuesta = JSON.parse(response.text);
        } catch (err) {
          M.exception(err);
        }
        success(respuesta);
      });
    });
    
    return urlPromise_;
  }

  createView(map) {
    // .. posible definicion de  M.template.compileSync
    
    const promise = new Promise((success, fail) => {
      // Llamar a nuestro metodo auxiliar
      this.getUrl().then((respuestaUrl) => {
        // Ya disponemos del json de respuesta
        const html = M.template.compileSync(template, {'vars' : { 'nombre': respuestaUrl.informacion}});
        // Añadir código dependiente del DOM
        success(html);
      })
    });
    
    return promise;
  }
``` 