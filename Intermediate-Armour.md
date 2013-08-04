## This tutorial continues from the principles in the [Basic Armour tutorial](Basic-Armour).  If you haven't read that first, you might miss some important context.

## Basic continued: Ductility 101
The ACF Armour Tool lets you set the armour thickness precisely.  It also contains another slider, for ductility.
Ductility is a measure of the flexibility of an armour.  Very flexible materials are ductile, and survive well under stress but offer very small levels of resistance to penetration.  On the other side, very inflexible materials are liable to shatter under stress but offer very good protection against penetration.
ACF uses the concepts of health and armour to model ductility.  Ductile materials have large health values and small armour values.  Fragile armour has very low health, but very high armour.
### How to use ductility
The ductility slider in the ACF Armour Tool measures the ductility value in a range between -99 to 99.  Negative numbers make the armour less ductile, and positive numbers makes the armour more ductile.  At zero, the slider balances the armour ductility equally.
### Fragile armour
Fragile armour is effective against all shells which rely on initial penetration to damage your vehicle.  See the [Shell Library](Shell-Library) for more information on which shells these are.
This armour is very vulnerable to explosions.  All shells which explode will quickly break fragile armour.
### Ductile armour
Ductile armour will stop all shells which do not rely on penetration to do damage to your vehicle.  See the [Shell Library](Shell-Library) for more information on which shells these are.
This armour is very ineffective against penetration.  All shells which attempt to pierce will probably pass through ductile armour.
### The danger of extremes (why 99/-99 will get you killed)
After learning about ductility, it sounds like a great idea to use fully fragile armour to make an impenetrable tank, or very ductile armour to roll out of explosions intact.  This is a bad idea because your opponents frequently carry shells which can inflict both kinds of damage.  Good armour is a balance between the two extremes: materials which can survive reasonable stresses and provide adequate armour value will protect a vehicle from the most common forms of harm.
There are situations where combining biased armour can result in incredibly tough vehicle shells.  This is called armour compositing and is an advanced technique.  To learn more, visit the [Advanced Armour guide](Advanced-Armour)

# Armour concepts
## eRHA/sloping (+ infinite-length acf quirk [or should go in advanced?])
### Pancaking, pros+cons
## Layering (applique, spaced, composite, ricochet gutter)
### Layering lvl 2: intersections (aka how to be a total asshole)

# Layout concepts
## Distribution
### Heavy tank/Destroyer
### Light tank/APC
### Flank tank/speed-tanking
### Watercraft
### Aircraft: bombers, fighters, orbiters

# Questions? goto basic, goto faq
# Want more? goto advanced