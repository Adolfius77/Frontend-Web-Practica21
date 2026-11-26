## Preguntas

¿qué pieza de React Router corresponde a router-outlet, a routerLink y a routerLinkActive?
router-outlet es como Outlet en React Router. routerLink es como Link. routerLinkActive es como NavLink con su clase activa

¿por qué la ruta comodín (**) va al final y la ruta vacía necesita pathMatch: 'full'?
La ruta ** va al final porque coincide con todo y Angular toma la primera que encuentra. Si va antes, se traga las demas. La ruta vacia necesita pathMatch full porque la cadena vacia es prefijo de todas las rutas,  sin eso siempre redirigiria a /clases.

¿dónde vive el valor de un campo en un formulario reactivo y en qué se diferencia del useState de React?
El valor vive en el FormControl, dentro del FormGroup del componente. Se lee con f.nombre.value. Con useState el valor suelto lo actualizas vos,  aca el control ya trae el valor, la validacion y el estado de touched.

¿qué regresa un validador propio cuando el valor es válido y cuando no, y cómo se relaciona con hasError?
Si el valor esta bien regresa null. Si esta mal regresa un objeto, por ejemplo multiploDe con el dato. Angular lo guarda en errors y hasError('multiploDe') es true cuando esa clave existe.

¿qué cambió en el servicio del catálogo y por qué ningún componente se enteró?
Antes el servicio tenia las clases en un arreglo local. Ahora usa httpResource para el GET /clases y saca data del sobre. Agrego cargando y error. Lo demas quedo igual, asi que los componentes leen los mismos signals y no notaron nada.

¿por qué no hizo falta iniciar sesión para leer el catálogo?
Porque GET /clases esta marcado como Publico en el backend. El guard de JWT lo deja pasar sin token. Solo escribir, o sea POST, PATCH y DELETE, pide login y rol admin.
