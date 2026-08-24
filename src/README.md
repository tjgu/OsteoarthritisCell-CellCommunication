This folder contains all the scripts necessary for doing the Cellchat analysis. Run these scripts in order below to reprocduce results. The Rmd files are scripts to run the analysis and all HTML files are corresponding rendered HTML reports that has the figures. 

1. compile_Zhang_data_0.Rmd, compile_Zhang_data_0.nb.html - Script to read all the raw files downloaded from the ARK portal, filter to the osteoarthritis samples and save as Seurat objects.

2. preprocess_Zhang_data_1.Rmd, preprocess_Zhang_data_1.nb.html - Script to perform QC, normalizations, scaling, dimensionality reduction and cell cycle regression. Finally, in this script, we visualize the various cell subpopulations (as supplied by the author) on the UMAP.

3. adt_analysis_2.Rmd, adt_analysis_2.nb.html - Optional. Script to analyze the protein expression from the CITE-seq data to visualize the cell types on the ADT based UMAPs.

4. plot_and_consolidate_3.Rmd, plot_and_consolidate_3.nb.html - In this script, we consolidate the cell types provided by the author into broader terms for all Osteo Arthritis (OA) samples. This is done, because the author-provided labels are too many and are not very distinguishable on the UMAP plots, indicating the cell types are very similar to each other. Consolidating helps in clearer demarcation of the populations which enables more clearer cellchat results. 

5. cellchat_analysis_3.Rmd, cellchat_analysis_3.nb.html - This script performs the cellchat analysis and shows the final plots from the analysis.

6. plot_and_consolidate_RA_3.Rmd, plot_and_consolidate_RA_3.nb.html - This script is similar to 4. but for all Rheumatoid Arthritis (RA) samples only. In this script, we consolidate the cell types provided by the author into broader terms. This is done, because the author-provided labels are too many and are not very distinguishable on the UMAP plots, indicating the cell types are very similar to each other. Consolidating helps in clearer demarcation of the populations which enables more clearer cellchat results. 

7. cellchat_analysis_RA_3.Rmd, cellchat_analysis_RA_3.nb.html - This script performs the cellchat analysis and shows the final plots from the analysis for RA samples.

8. compare_RA_OA.Rmd, compare_RA_OA.nb.html - This script compares the cellchat results from 5 and 7 to see the differences in cell-cell interaction activity between RA and OA samples. 

9. figures_for_publication_4.b.html, figures_for_publication_4.Rmd - Script to generate some heatmap plot options to plot Fibroblast T cell populations for publication.