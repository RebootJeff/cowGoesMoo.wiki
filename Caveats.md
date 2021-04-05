## Operating a bot

Due to the repetitive nature of the automated browsing, some websites might identify your instance of CowGoesMoo as a bot. I've run into issues where CowGoesMoo operates just fine on the CVS website, but then when I manually (ironic) browse the CVS vaccine site, it gives me error messages that suggest I'm a bot. This implies that it's marked my IP address for bot-like behavior.

One possible solution for this, is to use a VPN to change your IP address.

## CVS

To configure cities you want to check for CVS appointments, I suggest visiting [the CVS COVID vaccine webpage](https://www.cvs.com/immunizations/covid-19-vaccine) and looking at the list of cities for whichever states you're interested in. Then copy and paste the cities you care about into the `privateConfig.js` file.

## Vaccine Spotter API

* It's "very beta". [Changelog here](https://github.com/GUI/covid-vaccine-spotter/discussions/27).
* It updates its data once per minute, [according to the author](https://twitter.com/nickblah/status/1377050556452208643).

## Walgreens

* Walgreens has a tendency to give **_false positives_**. Their website will say "Appointments available", but what they really mean is "Appointments for a 1st dose are available, but there are no appointments for a 2nd dose, and you have to schedule both doses, so you can't actually get an appointment for a 1st dose. Oopsies! I guess we kinda suck?"
* Their site also has some cookie restriction. I haven't completely figured it out, but for now, the work-around is to run CowGoesMoo with `HIDE_BROWSER = false` (rather than the default of `true`) in your [config](https://github.com/RebootJeff/cowGoesMoo/blob/main/privateConfig-example.js#L42).