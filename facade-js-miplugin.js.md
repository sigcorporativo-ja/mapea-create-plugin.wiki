## miplugin.js  
El código comienza con la definición del módulo y la importación de las clases necesarias para el plugin, tras lo cual se comienza la construcción del mismo:  
```javascript  
/**
 * @module M/plugin/Miplugin
 */
import MipluginControl from './miplugincontrol';
import 'assets/css/miplugin';

class Miplugin extends M.Plugin {
...
```
**> Constructor**  
En este constructor lo primero será llamar al super(), para poder definir posteriormente los atributos internos:
```javascript  
constructor() {
    super();
     ...
```
Los atributos a definir dependerán de las necesidades funcionales. Por lo general, hay cuatro atributos que considerar:  

* El nombre del plugin
* El objeto mapa.
* El panel del plugin, en caso de que vaya a tener y gestionarlo.
* El o los controles que forman parte del plugin.  

Así lo anterior quedaría:  
```javascript  
constructor() {
   super();
   this.name = 'miPlugin';
   this.map_ = null;
   this.controls_ = [];
   this.panel_ = null;
}
```

**> addTo**   
Será llamado una vez que se añada al mapa. Este es el método principal de un plugin ya que recibe como parámetro la instancia del mapa sobre el cual funcionará. Las acciones que podemos realizar en este método incluyen:  
* Asignación del objeto mapa.
* Inicialización de posibles controles internos.
* Inicialización del posible panel contendor.  

Por ejemplo, si nuestro plugin contendrá un control, en este método será donde lo creemos y lo añadamos al mapa:  
```javascript  
addTo(map) {
   // Inicializamos controles;
   this.controls_.push(new M.control.miPluginControl());
   // Guardamos referencia al mapa contenedor
   this.map_ = map;
   this.map_.addControls(this.controls_);
};
```  
Si el plugin dispone de un Panel, al añadir el control al mismo, este lo añadrirá a su vez al mapa, por lo que no tendremos que hacerlo explícitamente:

```javascript  
  this.panel_ = new M.ui.Panel('mipanel', {
                "collapsible": false,
                "className": "m-map-info",
                "position": M.ui.position.TR
        });
    }
  // esto asigna a su vez el panel al control
  this.panel_.addControls(this.controls_);
  this.map_.addPanels(this.panel_);
```  
Es recomendable que después de añadir el plugin al mapa, se lance el evento **M.evt.ADDED_TO_MAP**. Cada plugin, en función de su lógica interna, deberá hacer unas u otras comprobaciones previas (¿están inicializados los controles internos? etc.).  

Podemos aprovechar dicho evento para realizar las acciones que necesitemos ejecutar posteriormente a la adición del Panel al mapa, por ejemplo si nuestro panel es "collapsible", pero queremos que aparezca abierto por defecto:

```javascript
  var this_ = this;  
  this.panel_ = new M.ui.Panel('mipanel', {
                "collapsible": true,
                "className": "m-map-info",
                "position": M.ui.position.TR
        });
    }
  // Después de añadirlo, lo abrimos
  this.panel_.on(M.evt.ADDED_TO_MAP, function (html) {
    this_.panel_.open();
  });

  // esto asigna a su vez el panel al control
  this.panel_.addControls(this.controls_);
  this.map_.addPanels(this.panel_);
```  

**> destroy**  
Este método será ejecutado cuando el plugin sea removido del mapa. Es decir, será en este método donde tendremos que deshacer los cambios que realizó dicho plugin. Por ejemplo, para el caso anterior, tendremos que eliminar el control personalizado del mapa:  
```javascript  
destroy(map) {
   this.map_.removeControls(this.controls_);
   this.map_ = null;
};
```
**> getControls**  
Dar acceso a los posibles controles internos desde fuera del plugin es opcional, el desarrollador deberá evaluar si es necesario o si facilita su uso.  
```javascript  
getControls() {
    return this.controls_;
};
```