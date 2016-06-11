# Procesamiento de tickets de compra

Descripción
Una cadena de hipermercados quiere procesar los tickets de los clientes. La información
de los pedidos se encuentra almacenada en ficheros con el siguiente formato:

***

3
<br>
3 Futech Mi_primera_tablet 2 7.95
<br>
1 El_general_en_su_laberinto Gabriel_García_Márquez 23.50
<br>
2 Carne_picada 1 4.56

***

La primera linea indica el número de ítems en la lista. Las siguientes contienen la
información de los diferentes ítems. El primer campo indica de qué tipo de ítem se trata (1:
libros; 2: supermercado; 3: juguetes). Cada tipo de ítem lleva asociados campos diferentes.

• Si el ítem es un libro, a continuación del tipo aparece el titulo del libro, el nombre
del autor y el precio.

• Si el ítem es un producto del supermercado, a continuación del tipo aparece el
nombre del producto, la cantidad y el precio.

• Si el ítem es un juguete, a continuación del tipo aparece la marca, el nombre del
juguete, la cantidad y el precio.

Todos los precios aparecen sin IVA. Cada tipo de producto tiene un IVA distinto. Los
libros un 16%, los productos del supermercado un 8% y los juguetes un 21%.

Desarrollar un procesador de pedidos que proporcione las siguientes funcionalidades:

* Los items del pedido se almacenarán en un array. Se utilizará polimorfismo para
poder almacenar cualquier item, del tipo que sea, en el mismo array.

* Devolver el pvp del pedido completo. El pvp incluye el iva. Se utilizará
obligatoriamente polimorfismo para sumar el pvp de cada producto. Cada item
proporcionará un método pvp (que debe poderse usar de forma polimórfica).

* Devolver un string con toda la información del pedido y el total al final (un ticket
de compra). Este string contedrá una línea por item, más una última línea con el
total de la compra. Los ítems se representan de la siguiente forma:
o Libros: <titulo> <pvp>
o Supermercado: <cantidad> <nombre producto> <pvp por unidad>
o Juguetes: <cantidad> <modelo> <pvp por unidad>
