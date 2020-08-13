Several graphs are available, each one displaying specific data related to the genes.

## Evolution bootstrap

[[images/bootstrap.png|alt=The bootstrap panel]]

This panel allows you to calculate if your current set of genes is conserved, divergent or neutral in comparison to the genome.

It uses a statistics method called [Bootstrapping](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#bootstrapping). See the glossary for more information.

Simply click the **Run** button to start the bootstrap. Depending on the traffic of the website, it can take some time.

## dNdS by taxon

[[images/dnds-by-taxon.png|alt=The dN/dS by taxon panel]]

This graph shows the value of [dN/dS](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#dnds) for each gene. Eight species can be compared:

* ***Homo sapiens***: the reference human genome [hg19](https://genome.ucsc.edu/cgi-bin/hgGateway).
* **Altaï**: a Neanderthal from the Altaï mountains (genome [here](http://cdna.eva.mpg.de/neandertal/altai/AltaiNeandertal/)).
* **Denisovan**: a new species discovered in 2010 at the Denisovan cave in the Altaï mountains (genome [here](http://cdna.eva.mpg.de/neandertal/altai/Denisovan/)).
* ***Pan troglodytes***: the common chimpanzee ([panTro4](https://genome.ucsc.edu/cgi-bin/hgGateway?db=panTro4)).
* ***Gorilla gorilla***: the western gorilla ([gorGor3](https://genome.ucsc.edu/cgi-bin/hgGateway?db=gorGor3)).
* ***Pongo abelii***: the Sumatran orangutan ([ponAbe2](https://genome.ucsc.edu/cgi-bin/hgGateway?db=ponAbe2)).
* ***Macaca mulatta***: the rhesus macaque ([rheMac3](https://genome.ucsc.edu/cgi-bin/hgGateway?db=rheMac3)).
* ***Callithrix jacchus***: the common marmoset ([calJac3](https://genome.ucsc.edu/cgi-bin/hgGateway?db=calJac3)).

## Modern humans

[[images/modern-humans.png|alt=The modern humans panel]]

This graph shows the relationship between the values of human [dN/dS](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#dnds) and [pN/pS](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#pnps) for each gene.

You can thus see if a gene is more or less variable through human evolution (dN/dS), human population (pN/pS) or both.

The 1σ and 2σ **standard deviations** are displayed as gray zones. The **means** are the gray lines, and the **medians** are the blue dotted lines.

## Primate evolution

[[images/primate-evolution.png|alt=The primate evolution panel]]

This graph shows the relationship between [dN](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#dn) and [dS](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#ds) for all the species previously described.

For convenience, you can **hide some species** data by clicking on their name in the caption.

If you want to see **only one species** data, double click on its name.

## Neanderthal introgression

[[images/neanderthal-introgression.png|alt=The Neanderthal introgression panel]]

This graph shows the Neanderthal [introgression](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#introgression) measures of each gene for the European (X axis) and Asian (Y axis) populations.

The X and Y axis correspond to the average probability of Neanderthal introgression across SNPs within the CCDS of the gene.

The 1σ and 2σ **standard deviations** are displayed as gray zones. The **means** are the gray lines, and the **medians** are the blue dotted lines.

## Human left hemisphere

[[images/human-left-hemisphere.png|alt=The human left hemisphere panel]]

This graph shows the [expression specificity](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#expression-specificity) of the genes in different regions of the brain.

The 3D model was computed by [French L. and Paus T. 2015](https://doi.org/10.3389/fnins.2015.00323) from the Allen Human Brain Atlas. The [BrainBrowser](https://brainbrowser.cbrain.mcgill.ca/) library was used to generate the brain.

### Switching between expression levels and specificty

Click on the **expression** or **specificty** buttons to change the type of data you want to display.

The expression levels are represented by a scale of **red** to **green**, black being the zero.

* **Red**: the gene is highly expressed in this area.
* **Black**: the expression of this gene is in the mean.
* **Green**: the gene is little expressed in this area.

The specificty is represented by a scale of **yellow** to **blue**, black being the zero.

* **Yellow**: the gene is specifically expressed in this area.
* **Black**: no particular specificity for this gene.
* **Green**: the gene is specifically not expressed in this area.

### Manipulating the brain

The brain itself is fully movable by clicking and dragging with the mouse.

You can **click on a region** to highlight it and display its name in the drop-down menu on the left. Click again on the region to reset it.
You can also **select a region** in the drop-down menu to highlight the corresponding area in the brain.

If you moved the brain too much and want to **reset the view**, just double click outside the brain to make it go back to its original position.

### Data for a gene of interest

By default, the brain displays the **median** expression specificity of the current set of genes you requested. If you want to see the data for only one gene, go to the **side menu**, click on the gene, and then on the **brain expression** button.
The name of the gene will be displayed in the caption on the left of the brain, with a button to reset to the default.

## Fetal brain

[[images/fetal-human-brain.png|alt=The fetal human brain panel]]

This graph shows the [expression specificity](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#expression-specificity) of the genes in 4 different [regions](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#brain-regions) of the *Homo sapiens* fetal brain.

A positive value indicates that the gene is specifically expressed in the corresponding region of the brain, at the fetal stage.

A negative value indicates that the gene is specifically not expressed, which means it is expressed elsewhere but not in the corresponding region.

## Adult brain

[[images/adult-human-brain.png|alt=The adult human brain panel]]

This graph shows the [expression specificity](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#expression-specificity) of the genes in 4 different [regions](https://github.com/GHFC/neanderthal-synapse/wiki/Glossary#brain-regions) of the *Homo sapiens* adult brain.

A positive value indicates that the gene is specifically expressed in the corresponding region of the brain, at the adult stage.

A negative value indicates that the gene is specifically not expressed, which means it is expressed elsewhere but not in the corresponding region.

You can quickly compare the different regions with the color scale of the associated brain map.

**IMPORTANT**: even if this brain map reacts to all the other graphs, according to the interactivity logic of the interface, **this brain shows only the expression for the adult brain**.
