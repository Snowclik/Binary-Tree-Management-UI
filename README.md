# Gestion de Arboles Binarios (BST) - UI Educativa

Aplicacion web en un solo archivo HTML para aprender y practicar Arboles Binarios de Busqueda (BST). Permite insertar, eliminar y recorrer nodos con una visualizacion SVG en tiempo real y panel de estadisticas.

## Objetivo academico

Este proyecto esta orientado a estudiantes universitarios de estructuras de datos. La interfaz ayuda a entender:
- Propiedades de un BST
- Operaciones basicas (insertar, eliminar, buscar)
- Recorridos clasicos (preorden, inorden, postorden)
- Altura del arbol y numero de nodos
- Impacto de la insercion en la estructura

## Caracteristicas principales

- Interfaz minimalista con estilo glass y bordes redondeados
- Insercion y eliminacion de valores numericos
- Recorridos: preorden, inorden, postorden
- Panel de estadisticas (total de nodos y altura)
- Visualizacion SVG de nodos y aristas
- Mensajes de estado para reducir errores de uso
- Sin dependencias ni compilacion

## Captura conceptual (como funciona)

1. Ingresa un valor numerico.
2. Presiona "Agregar" para insertarlo en el BST.
3. Presiona "Eliminar" para borrar un valor existente.
4. Selecciona el tipo de recorrido para ver el orden resultante.
5. Observa el arbol en el panel izquierdo y los datos en el panel derecho.

## Estructura del proyecto

- `binary_tree_app.html` : HTML, CSS y JavaScript en un solo archivo.
- `README.md` : Documentacion y guia academica.

## Requisitos

- Navegador moderno (Chrome, Edge, Firefox, Safari).
- No requiere servidor ni instalacion.

## Uso rapido

1. Abre `binary_tree_app.html` en tu navegador.
2. Inserta valores (enter o boton).
3. Visualiza recorridos y estadisticas.

## Explicacion teorica (BST)

### Definicion

Un Arbol Binario de Busqueda es un arbol binario en el que:
- Para cada nodo, todos los valores del subarbol izquierdo son menores.
- Todos los valores del subarbol derecho son mayores.

### Insercion

Se compara el valor con la raiz:
- Si es menor, se inserta en el subarbol izquierdo.
- Si es mayor, se inserta en el subarbol derecho.
El proceso se repite recursivamente.

Complejidad:
- Promedio: O(log n)
- Peor caso (arbol degenerado): O(n)

### Eliminacion

Casos clasicos:
1. Nodo hoja: se elimina directamente.
2. Nodo con un hijo: se reemplaza por su hijo.
3. Nodo con dos hijos: se reemplaza por el sucesor inorden (minimo del subarbol derecho).

Complejidad:
- Promedio: O(log n)
- Peor caso: O(n)

### Recorridos

- Preorden: Raiz -> Izquierda -> Derecha
- Inorden: Izquierda -> Raiz -> Derecha (en BST produce valores ordenados)
- Postorden: Izquierda -> Derecha -> Raiz

Complejidad:
- O(n) para cada recorrido

### Altura del arbol

Altura = 1 + max(altura_izq, altura_der)

Complejidad:
- O(n) para calcular en el peor caso

## Detalles de implementacion

En `binary_tree_app.html`:
- `TreeNode` representa un nodo con `value`, `left`, `right`.
- `BinarySearchTree` implementa `insert`, `delete`, `preorder`, `inorder`, `postorder`, `getHeight`, `countNodes`.
- La visualizacion usa SVG y calcula posiciones de nodos por nivel.

## Manejo de errores

Para evitar fallos de uso:
- Se valida que la entrada sea numerica.
- Se evita insertar duplicados.
- Se notifica si se intenta eliminar un valor inexistente.
- Se captura cualquier error al actualizar la vista.

## Personalizacion

Ideas de mejora:
- Agregar busqueda con resaltado del nodo encontrado.
- Implementar balanceo (AVL o Red-Black).
- Animaciones de insercion/eliminacion.
- Exportar/importar arbol en JSON.

## Licencia

Uso libre para fines educativos y academicos.

## Autor y creditos

Proyecto creado para apoyar el aprendizaje de estructuras de datos.
