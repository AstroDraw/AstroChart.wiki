AstroChart knows how to render the following symbols:  
`Sun, Moon, Mercury, Venus, Mars, Jupiter, Saturn, Uranus, Neptune, Pluto, Chiron, Lilith, NNode`

We want to have more symbols to make AstroChart better for anyone, so if you need a new symbol please open an [issue](https://github.com/AstroDraw/AstroChart/issues/new?assignees=&labels=symbol+request&template=symbol_request.md&title=).  

## Adding a new symbol  

_First, please check if there is no open issue related to this symbol._

1. Add the new symbol in [settings.js](https://github.com/AstroDraw/AstroChart/blob/main/project/src/settings.js#L82)
2. Create a function on `svg.js` that will draw the svg for the new symbol. You could check the existing functions as an example, like the [sun](https://github.com/AstroDraw/AstroChart/blob/main/project/src/svg.js#L218)
3. Update [getSymbol](https://github.com/AstroDraw/AstroChart/blob/main/project/src/svg.js#L49) function in `svg.js`
4. Open a PR 🎉 