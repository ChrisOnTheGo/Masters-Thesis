# Masters-Thesis

In this file, all my commmands are posted

PCA

plink2 --vcf Reindeer_maf0.05_bial.vcf.gz --allow-extra-chr --chr-set 34 --set-all-var-ids '@:#:$r:$a' --extract adj.ld.prune.ids --pca 10 --out pc

Vizualizing PCA

library(ggplot2)
eigenval <- scan("pca_noprune.eigenval")
pct_var <- eigenval / sum(eigenval) * 100
df <- data.frame(PC = factor(seq_along(eigenval), levels = seq_along(eigenval)), eigenval = eigenval, pct_var = pct_var)
p <- ggplot(df, aes(x = PC, y = eigenval, group = 1)) + geom_line() + geom_point(size = 3) + labs(x = "PC", y = "Variance explained", title = "Scree plot") + theme_bw()
ggsave("scree_plot.png", plot = p, width = 8, height = 6, dpi = 300)
