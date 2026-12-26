# Nebula Generator

Draws space nebulas from code, right in your browser. Pick five colours and get a glowing core, swirling gas, stars and light rays. There are no image assets and no dependencies.

**[Try it live](https://danielopoola.com/nebula/)**

![A blue nebula slowly turning while its light rays rotate the other way](media/animate.gif)

<sub>Sped up. The live version turns more slowly.</sub>

## Gallery

Click a nebula to open it in the live version and change it.

<table>
<tr>
<td align="center"><a href="https://danielopoola.com/nebula/#space=040a28&amp;cloud=1459bf&amp;highlight=40a6f2&amp;accent=594099&amp;core=bfe6ff&amp;seed=7"><img src="media/deep-blue.jpg" alt="Deep blue nebula" width="270"></a><br>Deep blue</td>
<td align="center"><a href="https://danielopoola.com/nebula/#space=14041f&amp;cloud=a3127a&amp;highlight=f25fc0&amp;accent=4a2ad9&amp;core=ffd9f2&amp;seed=21"><img src="media/magenta.jpg" alt="Magenta nebula" width="270"></a><br>Magenta</td>
<td align="center"><a href="https://danielopoola.com/nebula/#space=02140c&amp;cloud=0f8a4a&amp;highlight=5ff2a0&amp;accent=1f7fa6&amp;core=e0ffe9&amp;seed=42"><img src="media/emerald.jpg" alt="Emerald nebula" width="270"></a><br>Emerald</td>
</tr>
<tr>
<td align="center"><a href="https://danielopoola.com/nebula/#space=160403&amp;cloud=b3330f&amp;highlight=ffa133&amp;accent=7a0f4a&amp;core=fff0c9&amp;seed=99"><img src="media/inferno.jpg" alt="Inferno nebula" width="270"></a><br>Inferno</td>
<td align="center"><a href="https://danielopoola.com/nebula/#space=050b12&amp;cloud=3d7a99&amp;highlight=bfe9ff&amp;accent=6b6bb3&amp;core=ffffff&amp;seed=314"><img src="media/ice.jpg" alt="Ice nebula" width="270"></a><br>Ice</td>
<td align="center"><a href="https://danielopoola.com/nebula/#space=03110f&amp;cloud=0e6f6a&amp;highlight=ffc766&amp;accent=8a4b12&amp;core=fff3d6&amp;seed=1234"><img src="media/gold-teal.jpg" alt="Gold and teal nebula" width="270"></a><br>Gold and teal &#42;</td>
</tr>
<tr>
<td align="center"><a href="https://danielopoola.com/nebula/#space=0c0618&amp;cloud=5a2bb0&amp;highlight=ff8fb3&amp;accent=1f6fd1&amp;core=ffe6ee&amp;seed=2027"><img src="media/rose-violet.jpg" alt="Rose and violet nebula" width="270"></a><br>Rose and violet &#42;</td>
<td align="center"><a href="https://danielopoola.com/nebula/#space=070d02&amp;cloud=5f8f12&amp;highlight=e2ff5a&amp;accent=0f7f6a&amp;core=fbffd9&amp;seed=555"><img src="media/toxic.jpg" alt="Toxic nebula" width="270"></a><br>Toxic &#42;</td>
<td align="center"><a href="https://danielopoola.com/nebula/#space=050506&amp;cloud=5b5f6b&amp;highlight=d8dce6&amp;accent=3a3d47&amp;core=ffffff&amp;seed=808"><img src="media/mono.jpg" alt="Mono nebula" width="270"></a><br>Mono &#42;</td>
</tr>
</table>

<sub>&#42; Custom colours. The other five are built-in presets.</sub>

![The five presets fading into each other](media/presets.gif)

## Controls

| Control | What it does |
|---|---|
| Colour swatches | Set the space, cloud, highlight, accent and core colours |
| Swirl | Bends soft clouds into long wisps |
| Stars | Sets how many stars there are, from none to three times the default |
| Light rays | Sets how many rays come from the core, up to 60 |
| Ray softness | Blurs the rays into the gas |
| New seed | Makes a new nebula with the same settings |
| Animate | Turns the gas and the rays in opposite directions |

You can also download a 1920 × 1080 PNG, record a 10-second WebM, or copy a link that recreates the exact nebula.

**Swirl, from 0 to 800**

![Inferno clouds stretching into wisps as swirl goes up](media/swirl.gif)

**Stars at 0, 1 and 3**

<img src="media/stars-0.jpg" alt="No stars" width="32%"> <img src="media/stars-1.jpg" alt="Default stars" width="32%"> <img src="media/stars-3.jpg" alt="Three times as many stars" width="32%">

## Run it locally

```bash
git clone https://github.com/opooladaniel/nebula-generator.git
```

Then open `index.html` in a browser. There's nothing to install or build.

## How it works

1. **Noise:** random values on a grid are blended smoothly. Eight layers, each finer and fainter than the last, add up to cloud shapes (fractal value noise).
2. **Swirl:** a second noise field shifts where each pixel looks up its cloud. This is called domain warping, and it turns blobs into wisps.
3. **Colour:** a per-pixel formula mixes the five colours using the gas, the bright wisps, the dark dust and the distance from the core.
4. **Stars and rays:** these are drawn on top with additive blending, so they light up the gas instead of covering it.
5. **Speed:** the clouds are computed once at about a third of the final resolution and scaled up. Animating only rotates the finished layers.

It's all in [`nebula.js`](nebula.js). To add a preset, add a line to `PRESETS`.
