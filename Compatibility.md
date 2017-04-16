Some games need extra libraries, some are only 32bit, some are only 64bit. See also the [json list](https://github.com/kujeger/flatpak-gog/blob/master/archlist.json) which should contain games and their arches.

# Working

## 32bit
* [Baldur's Gate: Enhanced Edition](https://www.gog.com/game/baldurs_gate_enhanced_edition)
* [Baldur's Gate 2: Enhanced Edition](https://www.gog.com/game/baldurs_gate_2_enhanced_edition)
* [Icewind Dale: Enhanced Edition](https://www.gog.com/game/icewind_dale_enhanced_edition)
* [Planescape: Torment: Enhanced Edition](https://www.gog.com/game/planescape_torment_enhanced_edition)
* [Hotline Miami](https://www.gog.com/game/hotline_miami)
* [Crimsonland](https://www.gog.com/game/crimsonland)
* [Undertale](https://www.gog.com/game/undertale)
* [Space Pirates and Zombies](https://www.gog.com/game/space_pirates_and_zombies)
* [Costume Quest](https://www.gog.com/game/costume_quest) -- complains about s3tc, but works fine(?)
* [Machinarium Collector's Edition](https://www.gog.com/game/machinarium_collectors_edition)
* [Shadowrun: Dragonfall - Director's Cut](https://www.gog.com/game/shadowrun_dragonfall_directors_cut)

## 32+64bit
* [The Last Federation](https://www.gog.com/game/last_federation_the)
* [Owlboy](https://www.gog.com/game/owlboy)
* [Another World: 20th Anniversary Edition](https://www.gog.com/game/another_world_20th_anniversary_edition)
* [DEFCON](https://www.gog.com/game/defcon)
* [AI War: Fleet Command](https://www.gog.com/game/ai_war_fleet_command)
* [FTL: Advanced Edition](https://www.gog.com/game/faster_than_light)

## 64bit
* [Defender's Quest](https://www.gog.com/game/defenders_quest)

# Not Working

## 32bit
* [PixelJunk Shooter](https://www.gog.com/game/pixeljunk_shooter) -- `symbol lookup error: /lib/libxcb-dri3.so.0: undefined symbol: xcb_get_reply_fds`

## 32+64bit
* [Towerfall: Ascension](https://www.gog.com/game/towerfall_ascension)
* [Beneath a Steel Sky](https://www.gog.com/game/beneath_a_steel_sky) -- requires libcaca (possibly all scummvm games?)
* [BIT.TRIP Runner](https://www.gog.com/game/bittrip_runner) -- requires libSDL-1.2