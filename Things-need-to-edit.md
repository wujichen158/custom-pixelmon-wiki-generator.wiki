# Edit previous and next pixelmon
To edit this, you'll need to find the `{{PokemonPrevNextHead}}` part of your wiki strings. It's usually on the top of a page.

In this part, you'll need to fill `6` blanks:

e.g.: This is the `{{PokemonPrevNextHead}}` part of the River Mantine
```
{{PokemonPrevNextHead
|type = Water
|type2 = Ground
|prevnum = 
|prev = 
|prevform = 
|nextnum = 
|next = 
|nextform = }}
```

We can fill it like this:
```
{{PokemonPrevNextHead
|type = Water
|type2 = Ground
|prevnum = 2036
|prev = Eeveon
|prevform = None
|nextnum = 458
|next = Mantyke
|nextform = River}}
```

It's recommend to fill `None` when there're no forms for previous or next pixelmons.

After that, the previous pixelmon of River Mantine will be the Eeveon in None form, and the next one will be the Mantyke in River form.

# Custom moves

For those datapacks with custom moves, there're 2 things need to be done:

1. Add your new moves to [this template](https://custom-pixelmon.fandom.com/wiki/Template:CustomMoveLevel%2B)

Either directly editing or contacting me to add your new moves to this template. It follows the following format:

|`Move name`={{CustomMoveLevel|{{{1|1}}}|`Move name`|`type`|`damage category`|`power`|`acc`|`pp`}}`

If your move isn't a `Status` move, you can also add `|{{#switch: {{{3}}}|bold|stab='''|italic=''|{{{3|}}}}}}}` after the `pp` to apply the style of the same-type attack bonus.

Additionally, for those moves have no power/acc, use `—` instead of minus(`-`) to fill the parameters.

e.g.1, For a custom electric physical move called Static Chomp in Blackout's datapack -- Dawn Lycanroc:

`|Static Chomp={{CustomMoveLevel|{{{1|1}}}|Static Chomp|Electric|Physical|45|100|20|{{#switch: {{{3}}}|bold|stab='''|italic=''|{{{3|}}}}}}}`

e.g.2, For a custom water status move called Water Store created by me:

`|Water Store={{CustomMoveLevel|{{{1|1}}}|Water Store|Water|Status|—|—|10}}`

---

2. Write your custom moves in anothor format

In your custom pixelmon page, add your custom move like the following instead of using `{{MoveLevel+}}`:

`{{CustomMoveLevel+|50|Static Chomp}}`

`{{CustomMoveLevel+||Water Store}}` (Leave `level` to null to specify a level 0 move.)