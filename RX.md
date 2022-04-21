| Syntax      | Description |
| ----------- | ----------- |
| onNext      | Se manda a llamar cuándo emite algo |
| onError     | Indica si hubo algún fallo |
| onCompleted | Se manda a llamar despues de _onNext_ al final del tiempo|

### Single
    Solamente emite una sola cosa:

       onSuccess(T)
       onError()

```kotlin 
val a = 5
val b = 7

val singleAdd = Single.create<Int> { emitter ->

    if (a < 0 || b < 0)
        emitter.onError(Exception("The values cannot be negative"))
    else
        emitter.onSuccess(a + b)
}

singleAdd
    .subscribeOn(Schedulers.io())
    .observeOn(Schedulers.newThread())
    .subscribe({
        Log.d("RX", "Result: $it")
    }, {
        Log.d("RX", "Error: ${it.message}")
})
```

### Completable
    Solamente emite si acabo sin regresar ningún valor.

```kotlin
val completable = Completable.create { emitter ->
    try {
        Thread.sleep(2_000)
        emitter.onComplete()
    } catch (e: Exception) {
        emitter.onError(Exception("Error interrupted exception"))
    }
}

completable
    .subscribeOn(Schedulers.io())
    .observeOn(Schedulers.newThread())
    .subscribe({
        Log.d("RX", "Process complete")
    }, {
        Log.d("RX", "Error: ${it.message}")
})
```

### CompositeDisposable
    


