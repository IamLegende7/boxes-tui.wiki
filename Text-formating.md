### Text formatting

---

When using the `Label` class (or basically any other thing that displays a text, under the hood it's all using `Label`) you can use the following text formatting options to change things like colour. being bold/italic/underlined and similar.

The formatting options have to be enclosed by `//§` & `§//` and separated by `,`.  
As the formatting will be run through python's `.strip()` command, spaces, newline, tabs, etc can be added without consequences. (Most of the following examples have spaces, but you don't *need* any)

```python
options = """
            //§
                C:red, bold, italic
            §//
        """
Label(text=f'{options}This text is red, bold AND italic!')
```

All formatting options only apply up to the next formatting option:

```python
Label(text='//§C:red§//This text is red and //§C:green§//this text is green!//§§// (and this text is back to normal)')
```

Within these options you can set options that apply instead, if the Label is selected:

```python
Label(text='//§ C:red, bold, //S C:red-reverse, italic S//§//Hello World!')
```

**Note**: This will first remove all of the 'normal' options; if the normal options include `bold`, that doesn't need to mean that the inverted text is also bold, if you use this approach  

**Overview options**:

| Option       | Explanation                                                                                                                                                      | Example                                       |
| :----------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------- |
| `C:<colour>` | Sets the normal colour of the Text, `<colour>` is a int representing the colour pair or a key from `SHARED_VARS["COLOUR]`. If not set, colour pair 1 will be used | `C:3`, `C:red`                                |
| `//S`, `S//` | Specify the options inside that should be used if the Label is selected                                                                                          | `//S C:red-reverse, bold S//`                 |
| `reverse`    | The colour will be inverted. (**Note**: The colours can't be inverted twice (aka back))                                                                          | `C:3,reverse` -> selected and not look the same |
| `bold`       | This will make the text **bold**                                                                                                                                 | --                                            |
| `italic`     | This will make the text *italic*                                                                                                                                 | --                                            |
| `dim`        | This will dim the colours of the text                                                                                                                            | --                                            |
| `underline`  | This will <ins>underline</ins> the text                                                                                                                          | --                                            |
| `standout`   | This will apply `curses.A_STANDOUT`, which just seems to invert the colour or something; I'm not sure what this is; look into the curses docs                    | --                                            |

You can also pass in other options as "string-yfied" ints:

```python
Label(text=f'//§{str(curses.A_BLINK)}§//*Blink!*')
```