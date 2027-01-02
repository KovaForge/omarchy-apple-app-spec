# Omarchy Apple app spec

How to build apps and games that feel at home on an iPad running [Omarchy A](https://github.com/OrchardLinux/omarchy-a). It comes from what we learned by running, patching and building for a real iPad 7. Every KovaForge app and game for Omarchy on Apple devices follows it, and anyone else is welcome to.

- **[SPEC.md](SPEC.md):** the rules, each with its reason and how we know it.
- **[CHECKLIST.md](CHECKLIST.md):** copy it into your app as `docs/CONFORMANCE.md` and fill it in.
- **[templates/](templates):** a launcher entry and a package recipe to start from.

**Making a game?** Follow the [Omarchy Apple game spec](https://github.com/kovaforge-games/omarchy-apple-game-spec) as well: frame rate, budgets, heat and a lag test for the iPad 7.

## The ten that matter most

1. Handle touch yourself. A window that does not listen for touch gets no finger input at all.
2. Build for plain ARMv8.0 and 16K memory pages, or the app will not start on older iPads.
3. Keep the outer edges of the screen free of controls: the system's swipes start there.
4. Make targets at least 44 px, or 64 px for children. Nothing may depend on hover or a right click.
5. Give every text field a visible way to paste by touch.
6. Draw nothing and compute nothing while nothing changes or the window is hidden.
7. Save all the time, and be ready for sleep within 5 seconds.
8. Make the window's app id match the launcher entry, so that a second tap brings the app back.
9. Keep the rules of the app or game apart from the window, and test them without a screen.
10. Call it done only after someone has used it on a real iPad, in both orientations.

## Apps that follow it

| App | What it is | State |
|---|---|---|
| [OmaSalon](https://github.com/kovaforge-games/g010-omasalon) | Hair salon game for children | Early versions, tried on an iPad 7 |
| A drawing app, not public yet | Touch and pen drawing | Foundation tested on an iPad 7, app not built yet |

## Relation to Omarchy A's own guide

Omarchy A ships a guide for apps in its `omarchy-a-app` skill, with a small Snake game as example. Read it too. It covers quick QML apps for every device, from 1 GB phones up, and the extra rules for apps that are to ship inside Omarchy A. This spec goes further for apps that are installed as packages on iPads. Section 13 lists where the two differ.

## Changing the spec

Open an issue or a pull request with what you saw, on which device, and the version of Omarchy A. Rule numbers are never reused.

MIT, see [LICENSE](LICENSE). This is an independent project, not affiliated with or endorsed by Apple, Omarchy or OrchardLinux.
