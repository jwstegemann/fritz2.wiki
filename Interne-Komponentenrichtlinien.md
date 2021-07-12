# DO NOT USE THIS ANYMORE!!!
Please use [Effective-fritz2-Components](Effective-fritz2-Components) instead!

# Komponenten Design Leitfaden

Neue Komponenten werden bis zur Freigabe durch das Team immer im [Inkubator Projekt](https://github.com/jwstegemann/fritz2-incubator) entwickelt!

## Dos
- Factory als Extension von ``RenderContext``: 
  ```
  fun RenderContext.myNewComponentFunction(
      // params
  ) : Unit // oder geeigneter Rückgabewert! (event oder handler)
  ```
  -> https://docs.fritz2.dev/ComponentLibrary.html#deep-dive
- optionale Store Übergabe ermöglichen
- event handling *immer* in separaten Kontext ``events`` anbieten:
  ```
  pushButton {
      events {
          clicks handledBy ...
      }
  }
  ```
- Komponenten-Klasse sollte vorhandene Interfaces und deren Implementierungen einbinden per delegation
  für gängige Properties, z.B. für die Sichtbarkeit und Bearbeitungsmodus (enabled / disabled usw)
  s. weiter unten die Vorschläge!
  ```
  class MyNewComponent : Mode by ModeImpl() {
      // offers now stuff like disabled { true } and so on
  }
  ```
- Übergabe von Property Werten:
  - Unterscheidung bezüglich Kontext
  - Kontextfreie Properties als Funktion:
    - z.B. ``label("foo")``, ``disabled(someFlowOfBoolean)``
  - Kontextbehaftete Properties als Lambda-Ausdruck setzbar machen (Aktuell keine implizite Regel erkennbar!)
    ```
    myNewComponent {
        enabled(true)
        label("foo")
        size { small } // Kontext im Theme
        items { // RenderContext
            p { ... }
        }
    }
    ```
- [Beobachten] so oft wie möglich Überladung insbesondere für dynamische Werte anbieten: ``Flow<T>`` und ``T``:
  ```
  // Beispiel pushButton:
    private var loadingText: (Button.() -> Unit)? = null

    fun loadingText(value: String) {
        loadingText = { span { +value } }
    }

    fun loadingText(value: Flow<String>) {
        loadingText = { span { value.asText() } }
    }

  // Beispiel checkBox
  val checked = DynamicComponentProperty(flowOf(false))
  ```
  - Dynamischer Aspekt muss individuell bewertet werden.
- Einheitliche Namensgebung:
  - Style:
    - ``color``
    - ``variant``
    - ``size``
    - ``spacing``
    - ``placement``; auch als Suffix ``{property}Placement`` (statt ``position``)
    - ``direction``
    - ``icon``
    - suffix ``Style``: ``{property}Style`` für Stysling von Teilelementen; z.B. ``labelStyle``, ``checkedStyle``
    - ``resizing`` statt ``resizeBehavior`` // Suffix ``Behavior`` vermeiden
  - Struktur:
    - ``header``
    - ``footer``
    - ``content``
    - ``items``
    - ``has{Foo}`` Präfix für Aktivierung optionaler Teilelemente (``boolean``); z.B. ``hasCloseButton``, ``hasArrow``
      - auch ``is{Foo}``
      - nach ``has`` oder ``is`` folgt also *immer* Substantiv!
      - bei Partizipien oder Adjektiven *kein* Präfix! z.B. ``enabled``, ``reversed``
      - Gegenbeispiel: ``iconRight`` bei ``pushButton`` -> muss weg, in ``iconPlacement`` ändern!
      ```
      stackUp {
        reversed(true) // Domänen spezifische Property -> aber Standard Präfix!
      }
      pushButton {
        loading(flowOfLoadingState)
      }
      modal {
        hasCloseButton(false)
      }
      popover {
         hasArrow(false)
      }
      ```
    - [Frage] label / text // was wofür???
      - dazu: ``errorMessage``, ``helperText``
  - Anderes:
    - ``trigger``
    - ``required``
    - ``disabled`` immer zusammen mit ``enabled`` anbieten
    - ``selected``; auch als Präfix: ``selectedRow``, ``selectedRows``
  - bei einzigartigen, spezifischen Properties einer Komponente, passenden Namen wählen; möglichst an gängiger Nomenklatur der Domäne orientieren:
    - Beispiel:
      - ``columns`` bei einer Tabelle
      - ``NavbarComponent.brand`` für Seitenkopf in Navbar
- Zugrunde liegendes HTML-Element in separaten Kontext ``element`` exponieren, wenn Komponenten "nur" dünner Wrapper ist:
  - ersetzt *nicht* ``events`` Kontext, dieser muss dennoch angeboten werden!
  - Beispiel ``inputField``, ``pushButton``
  ```
  inputField {
      // Properties der Komponente
      disabled(true)
      placeholder("Eingabe")
      events {
          changed handledBy ...
      }
      // Zugriff auf zugrunde liegendes HTML Element:
      element { // hier ``Input`` als Receiver (analog zu bisherigen ``base``)
        // disabled kann hier ebenfalls gesetzt werden; genau wie die events doppelt verdrahtet werden könnten!
        // wer diesen Sub-Kontext betritt, muss wissen was er tut!!!
      }
  }
  ```
  - ABER: Alle *gängigen* Properties von ``Input`` auch im Komponentenkontext anbieten!
  - User muss wissen, was er tut -> kein Schutz gegen doppelte / widersprüchliche Angaben
- Variante für Exposition: Komponenten, die mehrere Elemente gruppieren, z.B. ``checkBoxGroup``:
  - statt ``element`` Plural Variante ``elements`` anbieten, darin dann geeignete Subkontexte:
  ```
  checkBoxGroup {
      elements {
          group { // ``Div -> Unit``

          }
          inputs { // ``Input -> Unit``

          }
      }
  }
  ```
  - ABER: NOCH NICHT ANBIETEN! Erst Use Case dafür abwarten!
- Properties von Komponenten müssen unabhängig bezüglich der Deklarationsreihenfolge sein:
  ```
  someComponent {
      a { ... }
      b { ... }
  }
  // should be equivalent
  someComponent {
      b { ... }
      a { ... }
  }
  ```
  - Tipp: solche Abhängigkeiten treten oftmals dann auf, wenn die Properties intern voneinander abhängen; die Auswertung muss dann entsprechend *verzögert* werden, um eine Entkopplung auf Client Seite zu erreichen! (vgl. ``formControl`` Deklaration einer custom ``validationMessage`` und des ``controls`` selbst)

## Dont's
- internen Store nach außen reichen!
- gleichen Namen zu Element der Standard HTML Elemente wählen: ``input`` für Input Komponente -> stattdessen neuen, einzigartigen Namen wählen ``inputField``
  - [Frage] geht das durch Änderung des ``RenderContext`` Typs jetzt?
- **Keine** öffentlichen ``vars`` im Komponenten Kontext anbieten! Werte nur per ``ComponentProperty``-Abstraktion oder in der Kombi aus Methode + ``private`` Feld anbieten!
