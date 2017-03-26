The more "static" part of gameplay, containers for cards.

Rather than using a template type system (like [[Cards|Card]]), the "table"/layout is provided as a single HTML+CSS definition, with the areas identified via an attribute (`data-card-area-name` or similar).

The areas should be block elements, which the framework will fill with cards. Behaviour of the framework when doing this filling is defined by configuration.

## Example configs

### Deck/draw pile

    {
        "name": "Main Deck",
        "facedown": true,
        "stacked": true,	// Stack cards on top of each other.
        "spreadOffset": {	// For a small pile, how far should each card be offset from the one below (using CSS measurements)
            "x": "4px",
            "y": "2px"
        },
        "spreadLimit": 5	// What is the maximum number of cards that should be shown spread, rather than a generic "pile".
    }