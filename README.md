# PokeDex

SwiftUI Pokédex with a retro green LCD screen. Tap a Pokémon in the grid to load it on the screen, then use the arrows to flip between three pages: sprite, bio (type, height, weight), and base stats.

Data comes from [PokeAPI](https://pokeapi.co).

## How it works

- `LazyVGrid` for the grid, loading 20 Pokémon at a time as you scroll (follows PokeAPI's `next` URL).
- Sprites are cached in memory (`NSCache`, 100 MB cap) and on disk, so nothing gets downloaded twice. PokeAPI asks clients to cache.
- MVVM: networking in `PokemonService`, state in `PokedexViewModel`.
- Light haptics on taps and page flips.
- Scanlines, a vignette, and segmented stat bars for the LCD look. Sprites use `.interpolation(.none)` to stay crisp.
- Stat bars are scaled to 160 instead of 255, since most Pokémon sit well under 100.

## Known issues

- Search only covers Pokémon you've already scrolled past. PokeAPI has no search endpoint, so the fix is to load the full list up front.
- `LCDScreenView.swift` does too much and should be split up.
- The arrows and the area outside the LCD don't match the retro style yet.

## Run

Only the Swift sources are checked in, no `.xcodeproj`. Make a new SwiftUI app in Xcode and drop the `PokeDex/` folder in.
