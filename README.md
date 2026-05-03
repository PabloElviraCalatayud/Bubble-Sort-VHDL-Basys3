# Bubble Sort en FPGA (Basys3, Vivado 2025.2)

## Introducción

El objetivo de esta práctica es implementar el algoritmo clásico **Bubble Sort** directamente en hardware utilizando VHDL sobre una FPGA Basys3, empleando la herramienta Vivado 2025.2.

Más allá de conseguir que el algoritmo funcione, la motivación principal es entender qué implica trasladar una solución pensada originalmente para ejecución secuencial (software) a un entorno completamente distinto como es el hardware digital. En este contexto, conceptos habituales como variables, bucles o asignaciones dejan de interpretarse como una secuencia de instrucciones y pasan a entenderse en términos de registros, lógica combinacional y sincronización mediante reloj.

El desarrollo del proyecto sigue una progresión intencionada. Se comienza con una implementación completamente explícita a nivel de flip-flop, donde cada bit almacenado tiene una correspondencia directa con hardware físico. A partir de ahí, el diseño evoluciona hacia descripciones más abstractas que permiten al sintetizador inferir automáticamente la arquitectura más adecuada, acercándose a la forma en la que se diseñaría un sistema real.

A lo largo del proceso se recorre el flujo completo de diseño en FPGA. Se construye el sistema desde sus bloques más básicos, se verifica su comportamiento mediante simulación apoyándose en asserts para automatizar la validación, se integra con periféricos reales de la placa como switches, botones y displays, y finalmente se implementa en la FPGA. Este recorrido permite no solo entender cómo funciona el algoritmo, sino también cómo se materializa en un sistema digital real.

Como punto de partida conceptual, el algoritmo en software puede expresarse de la siguiente forma:

```c
#include <stdio.h>

void bubble_sort(int arr[], int n) {
  for (int i = 0; i < n - 1; i++) {
    for (int j = 0; j < n - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        int tmp = arr[j];
        arr[j] = arr[j + 1];
        arr[j + 1] = tmp;
      }
    }
  }
}

int main() {
  int arr[4] = {4, 2, 3, 1};

  bubble_sort(arr, 4);

  for (int i = 0; i < 4; i++) {
    printf("%d ", arr[i]);
  }

  return 0;
}
