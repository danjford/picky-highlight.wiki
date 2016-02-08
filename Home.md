### Initialising

The following example will format the data and as no `el` option has been provided, it will append the formatted JSON to the `body`.

```

  var highlight = Highlight({
    data: { "one": 1, "two": 2, "three": 3 }
  });

```

### Options

- debug `{Boolean}`

This will turn on/off the debugging mode for both Ractive and the Highlighter.

- messages `{Object}`

This is where you can configure the various loading messages for the Highlighter. Such as when the data is being loaded from LocalStorage the default message is `Loading JSON from your previous session...`.

- localStorage `{Boolean}`

This will allow you to turn on/off whether or not you want the data to be backed up in LocalStorage so that when your users return, it will still be there for them to play around with.

- loading `{Boolean}`

This is the initial state of the Highlighter which defaults to false.

- data `{Object}`

If you want your Ractive instance to be initialised with Data then set it to this attribute.

- el `{String}`

The element that you want the Highlighter to append the HTML to, this will default to `body`.

- Spinner `{String}`

This is a string of HTML which you can use to replace the default provided 'loading spinner'.

## Dependencies

- [Ractive](http://www.ractivejs.org/)