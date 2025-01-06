# PlotHiC

**Note: PlotHiC is currently under quickl development. If you have any questions or new requirement, please [Open Issues](https://github.com/Jwindler/PlotHiC/issues/new) or provide us with your comments via the email below.**

Author: Zijie Jiang

Email: [jzjlab@163.com](mailto:jzjlab@163.com)



## Content

- [PlotHiC](#plothic)
  - [Content](#content)
  - [Install](#install)
    - [pip](#pip)
    - [conda](#conda)
  - [Usages](#usages)
    - [`.hic`  format](#hic--format)
    - [`bed` format (HiCPro)](#bed-format-hicpro)
    - [other parameter](#other-parameter)
    - [color map](#color-map)
  - [Dev](#dev)
  - [Citations](#citations)






## Install

- Dependency:  `python>=3.10`

### pip

```sh
# need python>=3.10
pip install plothic

```



### conda

```sh
# create plothic enviorment and install plothic
conda env create -n plothic -c bioconda plothic

```



## Usages

### `.hic`  format

- Input file: `genome.hic`

This file is taken directly from `3d-dna`, you need to select the final `hic` file (which has already been error adjusted and chromosome boundaries determined).

- Input file: `chr.tx` (3 columns as follows, use "\t" as separator)

1. This file is used for heatmap labeling. The first column is the name of the chromosome.
2. The second column is the length of the chromosome (this length is the length of the hic file in Juicebox and can be manually determined from Juicebox). 
3. The third column is the order in which the chromosomes are placed, which is used to customize the arrangement of chromosomes (for example, from max to min).

**Note:** the length is in .hic file, not true base length (example as below).

```sh
# name length index
Chr1	24800000	5
Chr2	44380000	4
Chr3	63338000	3
Chr4	81187000	2
Chr5	97650000	1
```



- Examples

1. **default**

```sh
# Default order (left)
plothic -hic genome.hic -chr chr.txt -r 100000

# -hic > .hic file 
# -chr > chromosome length (in .hic file)
# -r > resolution to visualization

```

![](https://s2.loli.net/2025/01/06/8TGQ6zAJI1gcsFO.png)



2. **Specific order**

```sh
plothic -hic genome.hic -chr chr.txt -r 100000 --order

# --order > Sort by the order in chr.txt(index)

```

![](https://s2.loli.net/2025/01/06/vPofsEDrdbMGOgU.png)

3. **split chromosomes**

```sh
plothic -hic genome.hic -chr chr.txt -r 100000 --hic-split split.txt

# --hic-split > split chromosome visualization (format as below)

```

- split.txt (loci in hic file)

```sh
# name start end 
Chr5 0  25000000
Chr4 25000000   44600000
Chr3 44600000   63400000
Chr2 63400000   81300000
Chr1 81300000   97600000
```

![](https://s2.loli.net/2025/01/06/RPhVpL8fW3BtTm4.png)





### `bed` format (HiCPro)

- Input file: `genome.matrix`
- Input file: `genome_abs.bed`

Both files are output from `HiCPro`. You can select a specific resolution based on your needs.

- Input file (optional): `order.txt`, the content and format as follows:

```sh
# chr_name order
NC_003070.9	1
NC_003071.7	4
NC_003074.8	3
NC_003075.7	5
NC_003076.8	2
```



- Examples

1. **default**

```sh
plothic -matrix sample_500000.matrix --abs-bed sample_500000_abs.bed -format png -cmap viridis --bar-max 10000 -g PlotHiC 

# -matrix > matrix file
# --abs-bed > abs bed file 
# -format > result format
# -cmap > viridis color
# --bar-max > max contact to show
# -g > Genome name to show top

```

![](https://s2.loli.net/2025/01/06/bEoaJ1fy8XewuUM.png)



2. **Specific order**

```sh
plothic -matrix sample_500000.matrix --abs-bed sample_500000_abs.bed -format png -cmap viridis --bar-max 10000 -g PlotHiC-order --abs-order order.txt

# --abs-order > Sort by the order in order.txt

```

![](https://s2.loli.net/2025/01/06/s4JzvKxhL59r3t8.png)



3. **split chromosomes**

```sh
plothic -matrix sample_500000.matrix --abs-bed sample_500000_abs.bed --bed-split

# --bed-split > set split chromosome visualization True

```

![image-20250106172101412](https://s2.loli.net/2025/01/06/Ktn6AqiXwQ2eVUo.png)



### other parameter

![](https://s2.loli.net/2025/01/06/KvXblr7NgQc6q49.png)



### color map

**PlotHiC** uses `YlOrRd` by default, you can choose more colors from [Matplotlib](https://matplotlib.org/stable/users/explain/colors/colormaps.html).

![](https://s2.loli.net/2024/11/13/MYZe56Vy2BT1tDp.png)



## Dev

**If you have any questions, please [Open Issues](https://github.com/Jwindler/PlotHiC/issues/new) or provide us with your comments via the email below.**



## Citations

**If you used PlotHiC in your research, please cite us:**

```sh
Zijie Jiang, Zhixiang Peng, Zhaoyuan Wei, Jiahe Sun, Yongjiang Luo, Lingzi Bie, Guoqing Zhang, Yi Wang, A deep learning-based method enables the automatic and accurate assembly of chromosome-level genomes, Nucleic Acids Research, 2024;, gkae789, https://doi.org/10.1093/nar/gkae789
```



