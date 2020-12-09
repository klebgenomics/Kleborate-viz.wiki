Kleborate-viz generates a number of interactive plots that are accessed via the plot tabs.

## Species summary
The species summary tab contains two stacked bar plots. The first shows the count of genomes by [resistance score](https://github.com/katholt/Kleborate/wiki/Scores-and-counts#resistance-score) and the second shows the counts by [virulence score](https://github.com/katholt/Kleborate/wiki/Scores-and-counts#virulence-score). Both plots are coloured by Kleborate [species assignment](https://github.com/katholt/Kleborate/wiki/Species-detection).

## Genotypes by STs
This tab shows a bar plot of counts for sequence types (STs) coloured by virulence and resistance genotypes. You can select the genotype to be displayed from the **annotation variable** dropdown box, and control the number of STs that are displayed using the **Number of STs** slider.

Below the bar plot is a heatmap showing resistance scores vs virulence scores. Each circle represents a different score combination, coloured by the number of genomes (darker colours = more genomes). You can **select a circle to subset the genomes** that are displayed in the bar plot above.

## Convergence by ST
At the top of this tab you will find a scatter plot showing the mean resistance and virulence scores by ST. The size of the points represents the number of genomes assigned to that ST. Hover your mouse over a point to see the ST and the mean score values. You can also select a point to view the corresponding genomes in the heatmap below, which shows the presence and absence of acquired virulence (blue) and resistance determinants (red, in columns). Genomes are shown in rows and clustered (when n > 2), with the cluster dendrogram shown to the right of the heatmap. Use your mouse to hover over the heatmap and display the genome IDs.

## K/O diversity by ST
This tab explores the diversity of capsule (K) loci and lipopolysaccharide (O) loci by ST. The top plot is a scatter plot showing the K locus Simpson's diversity vs O locus Simpson's diversity by ST. The size of the points represents the number of genomes assigned to that ST. Hover your mouse over a point to see the ST and the diversity values. Select a point to view the corresponding ST in the heatmap below, which shows O loci in columns and K loci in rows. The colour shading indicates the number of genomes with each combination. Hover your mouse over the coloured rectangles to see the K/O locus combination and the number of genomes.

## Temporal trends
These plots will only be displayed if you are viewing one of the built in datasets or have uploaded a metadata file containing a column called 'Year'. The two bar plots show the mean virulence scores and mean resistances scores by year. The line plot shows the mean number of acquired antimicrobial resistance (AMR) classes and genes by year.

## Sample trends
This plot will only be displayed if you are viewing one of the built in datasets or have uploaded a metadata file with columns that are not labelled as 'Year.' The plots is a scatter plot showing mean virulence and resistance scores by sample type. The size of the points represents the number of genomes assigned to that sample type. Hover your mouse over a point to see the sample type, number of genomes (n) and the mean score values. 

## Cumulative K/O prevalence
The line plots show the cumulative prevalence of K/O loci overall (top) and by geographical region (bottom, only displays if viewing the built in datasets or if you have uploaded a metadata file). The x-axes represent the number of distinct K or O loci, sorted from the most to least common overall. Hover your mouse over the lines to see the underlying values.

## MICs by AMR genotype
The boxplots show MICs by AMR genotypes, and will only display if you are viewing the built in EuSCAPE dataset or have uploaded your own MIC table. The X-axis is stratified by combination of beta-lactamase genes ('-' = none) and OmpK mutations (wt = wildtype; mut = one or more mutation). The data points are overlaid onto the boxplots and coloured by type of OmpK mutations as per the legend. Hover your mouse over a data point to see the underlying values.