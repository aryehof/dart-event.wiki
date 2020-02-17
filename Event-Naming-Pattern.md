In this pattern, Events are suffixed with 'Event' e.g. `valueChangedEvent`. If there is the need to wrap the broadcasting of the event in a function containing some additional processing or validation, then one would do so in a function prefixed with 'on' e.g. `onValueChanged`. The suffix 'Event' is removed from the 'on' function name.

    var _valueChangedEvent = Event();
    
    void onValueChanged() {
      // Some processing or validation
      if (someImportantValue != null) {
        _valueChangedEvent.broadcast();
      }
    }

    // One would indicated that the event occurred ...
    onValueChanged()

<- [[Main]] Page