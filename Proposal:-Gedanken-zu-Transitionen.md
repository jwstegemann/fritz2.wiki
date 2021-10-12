## Annahmen:
Es gibt zwei unterschiedliche Arten von Transitionen, die animiert werden sollen:
1. Transitionen, wenn Elemente in den DOM ein- und wieder ausgehängt werden
2. Transitionen, die durch hinzufügen und entfernen von CSS-Klassen entstehen.

## Transitionen bei Änderung des class-Attributes
Für letztere bedarf es keiner weiteren Unterstützung im Core. Im fritz2-tailwind-Projekt sind Beispiel-Animationen so definiert, dass beispielsweise die Änderung der Sichtbarkeit beim Ausblenden wartet, bis die Animation abgelaufen ist. Den Effekt kann man in der Demo und Menus und Tooltips sehen. Dazu gibt es eine minimale Tailwind-Erweiterung. Ein issue bei Tailwind selbst ist angelegt, um diese überflüssig zu machen. Das Feature wir in 3.0 (derzeit alpha) zur Verfügung stehen.

## Transitionen bei Änderungen am DOM-Baum

Hier liegt die Herausforderung darin, beim Einfügen, vor allem aber vor(!) dem Entfernen von DOM-Elementen zu warten, bis eine evtl. definierte Transition/Animation abgelaufen ist. DOM-Listener und ähnliche Techniken nützen hier nichts, da sie erst nach einer Änderung informieren.

Es gibt mehrere mögliche Ansätze:

## 1. TransitionRootContext

Mount-Points stellen einen speziellen TransactionRootContext zur Verfügung, auf dem die content-Lambdas ausgeführt werden. Dadurch wird eine Möglichkeit geboten, Transaktionen für bestimmte Elemente in einer Queue zu registrieren, während der Sub-Tree aufgebaut wird (API noch zu klären). Vor dem Ein- und Aushängen des Sub-Trees wird diese Queue abgearbeitet und auf das Ablaufen der Animationen gewartet.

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

Diese Variante ist in den transactions-branches von fritz2-core und fritz2-tailwind mit einer kleinen Demo implementiert.

> ### Vorteile
> * Performance-Overhead "nur" durch verwalten der Queues
> * funktioniert auch bei unterschiedlichen Animationen an Elementen tiefer in einem Subtree

> ### Nachteile
> * relativ komplizierte Umsetzung, die durch den speziellen Kontext tief eingreift

> ### Offene Fragen
> * gibt es spezielle animierte Mountpoints und "normale" oder nehmen wir den overhead überall in Kauf? (Parametersteuerung nicht möglich)
> * zum neuen Rendering-Konzept passt der Ansatz, dass RenderContext nur ein Alias für Tag<*> ist nicht mehr gut (?)


## 2. Data-Attributes und querySelector

Tags (und dann auch Komponenten) bekommen die Möglichkeit, die Definition der Transition als data-attributes in den DOM-Baum zu hängen. Vor dem Ein- und Aushängen eines erstellen Subtrees wird per QuerySelector nach solchen Knoten gesucht, die Animationen ausgeführt und gewartet.

```kotlin
div {
  transition(definition)
  +"test"
}
```

wird zu

```html
<div data-transition-enter="transition ease-out duration-100" 
     data-transition-enter-start="transform opacity-0 scale-95"
     data-transition-enter-end="transform opacity-100 scale-100"
     data-transition-leave="transition ease-in duration-75"
     data-transition-leave-start="transform opacity-100 scale-100"
     data-transition-leave=-end"transform opacity-0 scale-95">test</div>
```

> ### Vorteile
> * ohne tiefe Eingriffe zu implementieren
> * funktioniert auch bei unterschiedlichen Animationen an Elementen tiefer in einem Subtree
> * im DOM sichtbar (debugging, etc.)

> ### Nachteile
> * "relativ" großer overhead durch querySelectorAll-Aufruf bei jedem Rendering

> ### Offene Fragen
> * gibt es spezielle animierte Mountpoints und "normale" oder nehmen wir den overhead überall in Kauf? (Parametersteuerung hier möglich)


## 3. Transitionen direkt am Mountpoint

Transitionen sind nur direkt an Mountpoints erlaubt. Soll tiefer in einer Struktur animiert werden muss dort ein separater MountPoint aufgemacht werden

```kotlin
div {
  myFlow.render(transition = definition) {
     div { // dieses div wird animiert ein- und ausgeblendet
       div {
         myFlow.render(transition = otherDefinition) {
           p { // dieses p hat seine eigene Animation
             +"test
           }
         }
     }
  }
}
```

> ### Vorteile
> * ohne tiefe Eingriffe zu implementieren
> * gut lesbare API
> * quasi kein overhead
> * anhand des Parameters weiß der MountPoint, ob er animieren muss oder nicht

> ### Nachteile
> * overhead durch zusätzliche MountPoints auf dem selben Flow bei Animationen tiefer in der Hierarchie

> ### Offene Fragen

