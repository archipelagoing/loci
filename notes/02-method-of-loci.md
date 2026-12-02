# The method of loci

The method of loci is an ancient mnemonic technique, often called a memory palace, memory journey, or mind palace. A person imagines a familiar place, establishes a fixed route through it, and attaches vivid images to specific locations. To recall the information, they mentally retrace the route.

The technique belongs to the wider classical tradition of the art of memory. The [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/archives/spr2013/entries/mental-imagery/ancient-imagery-mnemonics.html) describes its association with Simonides and its later treatment by Roman rhetoricians such as Cicero and Quintilian. A recent [systematic review and meta-analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC12514325/) describes the method of loci as a visuospatial mnemonic technique and reviews evidence for its effectiveness.

## Basic procedure

1. Choose a familiar building, street, or route.
2. Fix a sequence of distinct locations.
3. Turn each item to remember into a vivid, unusual image.
4. Place one image at each location.
5. Mentally walk the route to retrieve the items.

The method uses spatial memory, order, and striking associations. Images are easier to retrieve when they are unusual, concrete, emotionally salient, exaggerated, or interactive. The route supplies order; the image supplies the content.

It can help with lists, speeches, vocabulary, names, concepts, and other ordered material. It is not perfect recall, however, and does not make every fact permanently available. A route can become confused, an image can be too vague, and unused memories can still fade. Retrieval practice and occasional review remain useful.

## Pseudocode

The following is a simplified algorithm. It treats a memory palace as a sequence of loci and assumes that the user can create and visualize images.

```text
function build_palace(place, number_of_loci):
    route = walk_through(place)
    loci = select_distinct_locations(route, number_of_loci)

    if count(loci) < number_of_loci:
        raise "Choose a longer or more familiar route"

    return loci


function encode(items, loci):
    if count(items) > count(loci):
        raise "Add more loci or divide the material into smaller groups"

    memories = []

    for each item, locus in pair_in_order(items, loci):
        image = make_image(item)
        image = make_vivid(image)
        image = make_interactive(image, locus)
        place(image, at=locus)
        append(memories, (locus, item, image))

    return memories


function retrieve(memories):
    recalled_items = []

    for each locus, item, image in memories in route_order:
        inspect(locus)
        reconstruct(image)
        append(recalled_items, item)

    return recalled_items
```

`make_image` is the creative step: it converts an abstract or verbal item into something that can be seen and acted upon. For example, to remember “telescope,” one might imagine an enormous telescope blocking the front door and emitting a beam of light. The more specific and memorable the interaction with the locus, the easier the later retrieval is likely to be.

## A compact example

To remember “bread, lemons, and batteries,” imagine walking through a home:

1. At the front door, a giant loaf of bread is wedged under the handle.
2. In the hallway, lemons roll everywhere and squirt juice at the walls.
3. On the desk, batteries jump like small electrical insects.

Walking the route in the same order should cue the three items.

## Relation to Holmes

The method of loci is the historical mnemonic idea most closely associated with the modern phrase “mind palace.” However, Conan Doyle does not describe Holmes constructing or walking through a memory palace. Holmes’s “brain-attic” is a metaphor about selecting knowledge; it is not a technical description of the method of loci.

In [*A Study in Scarlet*](https://www.gutenberg.org/files/244/244-h/244-h.htm), Holmes says that the brain is “like a little empty attic” and argues that a person should choose what to place in it. His concern is the selection and organization of useful knowledge. He does not give Watson instructions for choosing a route, placing images at locations, or mentally walking through a building.

The distinction is therefore:

| Idea | Main mechanism | Source or tradition |
| --- | --- | --- |
| Brain-attic | Select and organize useful knowledge | Doyle, *A Study in Scarlet* |
| Method of loci | Attach vivid images to ordered places and revisit the route | Classical art-of-memory tradition |
| BBC “mind palace” | A dramatic visual representation of memory and association | Modern adaptation |

The first two ideas overlap in their emphasis on mental organization, but they should not be treated as the same technique.

## Sources

- [Stanford Encyclopedia of Philosophy: “Mental Imagery in the Ancient World”](https://plato.stanford.edu/archives/spr2013/entries/mental-imagery/ancient-imagery-mnemonics.html) — historical overview of ancient imagery-based mnemonics and the method of loci.
- [The method of loci in the context of psychological research: A systematic review and meta-analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC12514325/) — modern terminology and research on the technique’s mnemonic effects.
- [Arthur Conan Doyle, *A Study in Scarlet*](https://www.gutenberg.org/files/244/244-h/244-h.htm) — primary source for Holmes’s “brain-attic” passage.
