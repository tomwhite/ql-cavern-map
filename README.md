# QL Cavern Map

A [map](https://tom-e-white.com/ql-cavern-map/) of the [QL Cavern](https://qlwiki.theqlforum.com/doku.php?id=qlwiki:ql_cavern) game from 1985.

## Notes

### Diamonds

For the number of diamonds in each cavern see ql-cavern.ods. There are 395 in total.

## How I made it

The game has a demo mode that conveniently cycles through each of the 50 caverns. So, using
an emulator ([Q-emuLator](https://www.terdina.net/ql/q-emulator.html)), I ran the demo and
captured the screen in a loop as follows:

```shell
while true; do
  sleep 0.9; /Users/tom/sw/quickss --quiet
done
```

I then manually chose a good image for each cavern, and saved in the `screenshots-demo` directory. This took a bit of judgment as the sprites flash on and off and I wanted them in the on state.

I then ran the following to crop the images to the extent of the cavern, so they would abut each other correctly.

```shell
for file in $(ls screenshots-demo); do
  magick screenshots-demo/$file -crop 448x302+88+88 images-demo/$file
done
```

The hard bit was working out the layout of the caverns. I did this by playing the game and visiting almost all of the caverns. For the ones I didn't manage to get to, I did a bit of inspired guessing.

Finally I created a [web page](https://tom-e-white.com/ql-cavern-map/) to display all the caverns in the correct layout.
