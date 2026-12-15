# PokeDex

A Pokédex for iPhone, built in SwiftUI. You get a grid of Pokémon and a little green LCD screen up top, and tapping one puts it on the screen. The arrows flip through three pages: the sprite, the basics (type, height, weight) and a bar chart of its battle stats. Everything comes from [PokeAPI](https://pokeapi.co).

I went a bit overboard on the retro look. There are scanlines, a vignette to fake that burned-in screen effect, stat bars made of chunky segments instead of smooth fills, and sprites drawn without anti-aliasing so the pixel art stays crisp. Sprites are cached in memory and on disk, which is probably overkill, but PokeAPI threatens to IP ban you if you don't cache, and I'd rather not find out.

It's not finished. The search bar only looks through the Pokémon you've already scrolled past (PokeAPI doesn't have a search endpoint, so the real fix is loading the whole list up front), LCDScreenView.swift has grown into a monster that needs splitting up, and the arrows don't look retro at all, which annoys me more than it should.

There's no Xcode project in the repo, just the Swift files, so to run it you'll need to make a new SwiftUI app and drop the PokeDex folder in.
