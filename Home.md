Este [paquete de desarrollo de plugins](https://github.com/sigcorporativo-ja/mapea-create-plugin) simplifica en gran medida el trabajo del programador, al automatizar la creación de su estructura. Partimos de la base de que se ha usado  y se dispone ya de la estructura del plugin, siguiendo las instrucciones del fichero [README.MD](https://github.com/sigcorporativo-ja/mapea-create-plugin/blob/master/README.md), y de que se dispone ya por tanto de los ficheros que se describen en esta guía.

**Fachada e implementación**  

En el desarrollo de Mapea 4 son importantes los conceptos de **fachada** e **implementación**. Uno de los objetivos de Mapea es independizar en medida de lo posible los desarrollos funcionales de las librerías de mapas en la que se apoyan (open layers, leaflet, etc.), de modo que adaptar un desarrollo a una nueva librería de mapas implique rehacer la menor parte posible.

Mapea 4 presenta una fachada común a todas las implementaciones con la que el desarrollador podrá realizar la mayoría de acciones. Bajo esta fachada están las distintas implementaciones que realizan las acciones concretas con las librerías en las que se basan.

Por tanto, a la hora de desarrollar un plugin es muy importante llevar a cabo todas las operaciones independientes de la librería de mapas base a la fachada del mismo, y dejar en la implementación las acciones que sí están ligadas a la librería base.  

**Referencias**  

Por último destacar que, como complemento a esta guía, el desarrollador siempre tendrá de referencia el código fuente de los plugins ya desarrollados para Mapea: https://github.com/sigcorporativo-ja/Mapea4/wiki/Plugins