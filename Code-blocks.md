It would be nice to have code blocks with annotations and customized highlights on top of syntax highlighting. Maybe that even exists.

```C++ ; annotations
int main //! highlight "main" ; annotate 1 \
// This is annotation 1
{
    return 0; //! annotate 2 \
              // This is annotation 2
    // This comment is not part of the annotation (no \)
}
```

Highlight could for instance be a background colour on a given word.
In previous example the word main would be highlighted.
The special part after //! would be interpreted and not rendered. Spaces before could be trimmed too.
The annotation would be for instance a number in a circle, aligned on the right with the code, not picked when copying.
The text of the annotation would be put below the code.

```C++
int main
{
    return 0;
    // This comment is not part of the annotation (no \)
}
```

This shows a basic rendering without annotations and highlights.