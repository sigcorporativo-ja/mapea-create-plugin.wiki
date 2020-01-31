Una vez definida la fachada del plugin, hay que desarrollar las distintas implementaciones que se deseen: _ol_, _leaflet_, etc. Recordemos que la fachada recogía la lógica no dependiente de la librería de mapas, que se usaba exclusivamente en la implementación.  

## mipluginControl.js  

**> Constructor**  
Provee la implementación como dependencia al igual que ocurría para la fachada, instancia la implementación del control, y llama al constructor padre de _M.impl.Control_:  
```javascript 
/**
 * @module M/impl/control/MipluginControl
 */

export class MipluginControl extends M.impl.Control {

  constructor() {
      super();
    }
```  
**> addTo**  
Define la forma de añadir el control con la implementación que estamos usando. Este método recibe el _mapa_ y el _html_ del control que habíamos definido previamente en el _createView_ de la fachada del control.  

Por ejemplo, si la implementación usada es OpenLayers, inciamos el control con OL y lo añadimos al mapa con su método específico:  
```javascript 
addTo(map, html) {
  this.facadeMap_ = map;

  ol.control.Control.call(this, {
     'element': element,
     'target': null
  });
  map.getMapImpl().addControl(this);
};
```  
La clase padre _M.impl.Control_ del que hereda nuestro control M.impl.control.MiControl ya realiza estos últimos pasos, por lo que podemos ahorrarnos código llamando al método _addTo_ del padre mediante:  
```javascript 
addTo(map, html) {
  super.addTo(map, html);
};
```  
**> activate, deactivate**  
Si queremos realizar acciones concretas sobre el mapa cuando el control se active o desactive tendremos que implementar los métodos _activate_ y _deactivate_ del control respectivamente:  
```javascript 
// Ocurre al activar en el botón
activate() {
   M.dialog.info('Hello World!');
};

// Ocurre al desactivar
deactivate() {
   M.dialog.info('Bye World!');
};
```  
**> destroy**  
// TODO
