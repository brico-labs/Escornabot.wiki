# Eventos de cambio de estado do Escornabot

Internamente, xenéranse eventos do _Escornabot_ que poden ser escoitados por 
distintos módulos para executar algo do que son capaces de manexar. Por exemplo,
un zoador pode emitir un _beep_ a cada pulsación de botón ou simular zoar unha
melodía cando remate o programa de movementos.

## Eventos programables

### Executando movemento (moveExecuting)

```
/**
 * Handles when a movement from the program has started its execution.
 * @param move The movement.
 */
virtual void moveExecuting(MOVE move);
```


### Movemento executado (moveExecuted)

```
/**
 * Handles when a movement from the program has finished its execution.
 * @param move The movement.
 */
virtual void moveExecuted(MOVE move);
```


### Movemento engadido ao programa (moveAdded)

```
/**
 * Handles when a new movement was added to the program.
 * @param move The movement.
 */
virtual void moveAdded(MOVE move);
```


### Comezou a execución dos movementos (programStarted)

```
/**
 * Handles when the program has started.
 * @param total_moves Total moves in the program.
 */
virtual void programStarted(uint8_t total_moves);
```


### Programa rematado (programFinished)

```
/**
 * Handles when the program has finished.
 */
virtual void programFinished();
```


### Borrado do programa (programReset)

```
/**
 * Handles when the program has reset.
 */
virtual void programReset();
```


### Execución do programa cancelada (programAborted)

```
/**
 * Handles when the program was aborted.
 * @param executed Number of executed moves after aborted.
 * @param total Total moves in the program.
 */
virtual void programAborted(uint8_t executed, uint8_t total);
```


## Recibir eventos

-ToDo-

## Lanzar eventos

-ToDo-