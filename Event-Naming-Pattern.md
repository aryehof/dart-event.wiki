In this pattern, Event names are suffixed with 'Event' e.g. `valueChangedEvent`.

    var _valueChangedEvent = Event();

If there is the need to wrap the broadcasting of the event in a function containing some additional processing or validation, then one would do so in a function prefixed with 'on' e.g. `onValueChanged`. The suffix 'Event' is removed from the 'on' function name.
 
    void onValueChanged() {
      // Some processing or validation
      if (someImportantValue != null) {
        _valueChangedEvent.broadcast();
      }
    }

Now would indicated that the event occurred, using ...

    onValueChanged()