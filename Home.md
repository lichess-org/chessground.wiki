# Basic usage
The following script will create a chessground object and attach it to the `body` element on the page.
```typescript
import { Chessground } from 'chessground';

const config = {};
const ground = Chessground(document.body, config);
```
To get the board to display correctly, you will need to include writesome css files. For examples, see the example CSS files for [chessground base](https://github.com/lichess-org/chessground/blob/master/assets/chessground.base.css), [the board](https://github.com/lichess-org/chessground/blob/master/assets/chessground.brown.css) and [the pieces](https://github.com/lichess-org/chessground/blob/master/assets/chessground.cburnett.css), files.