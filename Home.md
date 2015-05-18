## General
Tabber is a simple libgdx InputProcessor that encapsulates the mechanism of cycling through actor with the TAB KEY. Just like web forms and other 2D UIs.

## Usage
    `
    // 1
    Highlighter highlighter = Tabber.DEBUG_HIGHLIGHTER;
    // 2
    List<Actor> actorsToCycleThrough = Arrays.asList(actor1, actor2, actor3);
    Tabber tabber = new Tabber(actorsToCycleThrough, highlighter);
    // 3
    InputMultiPlexer plexer = new InputMultiPlexer(tabber, stage);
    Gdx.input.setInputProcessor(plexer);
    `
1. Create an instance of the inner interface Tabber.Highlighter. It controls the highlighting and unhighlighting of Actors. In other words, it enables the visualization of the cycling between different actors. See DEBUG_HIGHLIGHTER for an out-of-the-box simple Highlighter.
2. Create a Tabber instance and pass it an Iterable of the actors that should be cycled through.
3. Add the Tabber instance to the current input processing mechanism. (Usually this means creating an InputMultiPlexer and passing it the Tabber instance and the stage).

## DEBUG_HIGHLIGHTER
Tabber.DEBUG_HIGHLIGHTER is a simple Tabber.Highlighter instance that uses Actor#setDebug(true) and Actor#setDebug(false) to highlight and unhighlight Actors respectively. You can use it out of the box. As shown in the Usage section.

## Personal Note:
I uploaded this class mainly as a learning tool:
- Code review and/or any other form of advice and mentoring are welcome and encouraged.
- I'd like to contribute to open source projects, but I don't really know how to begin. I'm hoping this will get me going a little bit.