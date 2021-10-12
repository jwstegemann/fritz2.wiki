## Annahmen:
Es gibt zwei unterschiedliche Arten von Transitionen, animiert werden sollen:
1. Transitionen, wenn Elemente in den DOM ein- und wieder ausgehängt werden
2. Transitionen, die durch hinzufügen und entfernen von CSS-Klassen entstehen.

## Transitionen bei Änderung des class-Attributes
Für letztere bedarf es keiner weiteren Unterstützung im Core. Im Tailwind-Projekt sind Beispiel-Animationen so definiert, dass beispielsweise die Änderung der Sichtbarkeit beim Ausblenden wartet, bis die Animation abgelaufen ist. Dazu gibt es eine minimale Tailwind-Erweiterung. Ein issue bei Tailwind selbst ist angelegt.

## Transitionen bei Änderungen am DOM-Baum

Hier liegt die Herausforderung darin, beim Einfügen, vor allem aber vor(!) dem Entfernen von DOM-Elementen zu warten, bis eine evtl. definierte Transition/Animation abgelaufen ist. DOM-Listener und ähnliche Techniken nützen hier nichts, da sie erst nach eine Änderung informieren.

Es gibt mehrere mögliche Ansätze:

1. Mount-Points stellen einen speziellen TransactionRootContext zur Verfügung, auf dem die content-Lambdas ausgeführt werden. Dadurch wird eine Möglichkeit geboten (API noch zu klären), Transaktionen für bestimmte Elemente in eine Queue zu registrieren, während der Sub-Tree aufgebaut wird. Vor dem Ein- und Aushängen des Sub-Trees wird diese Queue abgearbeitet und auf das Ablauf gewartet.

```kotlin

div {
   myFlow.render { this: TransactionRootContext
       transaction(definition, div {
           + "this might be faded in"
              div {
                  transaction(definition, p {
                     + "also works in deeper hierarchies
                  })
              }
       })
   }
}
```


