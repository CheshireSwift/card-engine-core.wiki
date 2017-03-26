Implementer provides HTML+CSS/Vue template for layout and JSON data to populate.
Framework wraps provided HTML in a div (and attaches ID and possibly JSON data to it).

## Examples

### Playing cards

    // card.html
    <style>
        .card-spots {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
        }
    </style>
    <div>
        {{rank}}
        <img v-bind:src="suitUrl">
    </div>
    <div class="card-spots">
        <img v-bind:src="spotsUrl">
    </div>
    
    // JSON for 7 of Hearts
    {
        "rank": "7",
        "suitUrl": "/res/hearts/suit.png",
        "spotsUrl": "/res/hearts/7.png"
    }