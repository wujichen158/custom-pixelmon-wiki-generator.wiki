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

1. a
2. b