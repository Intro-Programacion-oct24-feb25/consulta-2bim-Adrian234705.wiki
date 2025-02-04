# RECURCIVIDAD
Un aspecto por demás interesante que representa el comportamiento de diferentes y variados fenómenos es la recursividad. La recursividad puede definirse como el proceso por el cual una función se llama a sí misma para resolver un problema, este concepto puede verse como un proceso que puede repetirse hasta el infinito si no es detenido en un nivel recursivo definido. 
# QUE ES LA RECURSIVIDAD 
La recursividad o recursión es un concepto que proviene de las matemáticas, y que aplicado al mundo de la programación nos permite resolver problemas o tareas donde las mismas pueden ser divididas en subtareas cuya funcionalidad es la misma. Dado que los subproblemas a resolver son de la misma naturaleza, se puede usar la misma función para resolverlos. Dicho de otra manera, una función recursiva es aquella que está definida en función de sí misma, por lo que se llama repetidamente a sí misma hasta llegar a un punto de salida. 
# VENTAJAS Y DESVENTAJAS DE ÑA RECURSIVIDAD 
## VENTAJAS 
1. Claridad y simplicidad : La recursividad puede conducir a una implementación más clara y concisa de algoritmos, especialmente para problemas que tienen una estructura recursiva natural.

2. Facilita la solución de problemas dividiendo : Al dividir un problema en subproblemas más pequeños y similares, la recursividad puede simplificar la solución de problemas complejos, ya que cada subproblema se puede resolver de manera independiente. 
## DEVENTAJAS 
1. Consumo de memoria : En algunos casos, la recursividad puede consumir más memoria que un enfoque iterativo equivalente debido a la pila de llamadas, lo que puede resultar en desbordamientos de pila (stack overflow) si se utiliza en problemas con profundidad recursiva significativa.

2. Eficiencia : En comparación con los enfoques iterativos, la recursividad puede ser menos eficiente en términos de tiempo de ejecución y consumo de recursos, especialmente para problemas que se pueden resolver de manera más eficiente con bucles.
### Bibliografía
* Recursividad –  acervo para el mejoramiento del aprendizaje de alumnos de  ingeniería, en Inteligencia Artificial. (s. f.). 
  https://virtual.cuautitlan.unam.mx/intar/?page_id=185 
*  Recursividad. (s. f.). El Libro de Python. https://ellibrodepython.com/recursividad 
* H, A. Q. (2024, 8 febrero). Explorando la Recursividad en Java con Ejemplos Prácticos. Medium. https://amsoft.medium.com/explorando-la-recursividad-en-java-con-ejemplos-pr%C3%A1cticos-b7d5f22302f2. 
 ### Nota: Buenas Noches Inge disculpara por los ejemplos que no los subi como repositorio lo que pasa esque mi laptop anda mal con el git bash y no se me actualiza lo que subo asi que le subi como notas de igual forma le dejo los ejemplos por aqui espero comprenda gracias
### EJEMPLO JAVA 
public class FactorialRecursivo {

    public static int calcularFactorial(int n) {
        // Caso base: si n es 0, el factorial es 1
        if (n == 0) {
            return 1;
        } else {
            // Caso recursivo: n! = n * (n-1)!
            return n * calcularFactorial(n - 1);
        }
    }

    public static void main(String[] args) {
        int numero = 5;
        int factorial = calcularFactorial(numero);
        System.out.println("El factorial de " + numero + " es " + factorial);
    }
}
### EJEMPLOPYTHON 
def factorial(n):
  """
  Calcula el factorial de un número entero no negativo de forma recursiva.

  Args:
    n: El número entero no negativo.

  Returns:
    El factorial de n.
  """
  if n == 0:  # Caso base
    return 1
  else:  # Caso recursivo
    return n * factorial(n - 1)

# Ejemplo de uso
resultado = factorial(5)
print(f"El factorial de 5 es: {resultado}")  # Imprime: El factorial de 5 es: 120


