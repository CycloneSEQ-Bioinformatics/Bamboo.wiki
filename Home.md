# Bamboo帮助文档

Bamboo程序的主要功能是对基因组数据进行有参考基因组和无参考基因组分析，并生成相应的报告。程序包含多个模块，每个模块负责特定的功能。本文档包括Bamboo的架构、使用说明和生成图片的解读：

## Bamboo程序架构

- `main.py`：主程序入口，负责解析命令行参数并调用相应的功能模块。

- `alignment.py`：多进程的有参分析模块，负责处理BAM文件和参考基因组。

- `sequence.py`：无参分析模块，负责处理FASTQ文件。

- `plot.py`：画图模块，负责生成各种统计图表。

## 主程序模块（main.py）

主程序模块负责解析命令行参数并调用其他模块的函数来完成具体的任务。主要包括以下几个部分：

### 命令行参数解析

使用`argparse`库解析用户输入的命令行参数，支持以下主要参数：

#### 通用参数

- `--output_dir`：输出目录路径。
- `--cpu_num`：并行处理的CPU数量。默认1，多进程会使用更多内存，目前未开放多进程。
- `--sample_size`：抽样大小，默认十万条序列。
- `--seed`：随机种子。
- `--keep-intermediates`：保留分析中间产生的临时文件，包括抽样产生的reads和bam分析中reads的错误信息。

#### 有参分析参数

- `--bam_path`：输入的BAM文件路径。
- `--reference_path`：参考基因组的FASTA文件路径。
- `--realign`：是否重新比对BAM文件，对于未使用minimap --eqx参数比对得到的bam文件，必须使用该参数才可以进行bam文件的有参分析。
- `--minimap2_path`：Minimap2可执行文件路径。
- `--samtools_path`：Samtools可执行文件路径。

#### 无参分析参数

- `--sequence_path`：输入的FASTQ文件路径。

### 工具检查

通过`which`函数检查依赖工具（如`samtools`和`minimap2`）是否安装，如果未安装则发出警告或错误提示。

### 路径和目录检查

检查输出目录是否存在，如果不存在则本程序自动新建，如果目录已存在但不为空则报错。

### 任务执行

根据用户输入的参数，决定执行以下任务之一：

- **无参考基因组分析（Sequence Analysis）**：处理FASTQ文件，执行无参分析。
- **基于基因组的分析（Alignment Analysis）**：处理BAM文件和参考基因组，执行比对分析。
- **包括无参和有参的综合分析（Sequence and Alignment Analysis）**:输入fastq文件和参考基因组，程序自动进行无参分析，比对和基于基因组的分析。

## 无参分析模块（sequence.py）

无参分析模块主要用于对FASTQ文件进行分析，包含以下功能：

### 数据采样

对输入的FASTQ文件进行蓄水池抽样，确保随机且均匀地选取子集。

### 质量值计算
基于fastq提供的碱基quality信息进行计算

### 测序深度计算

### 序列组成信息计算
包括reads的GC含量和各种类碱基在末端的占比，homopolymer、heteropolymer统计等

### 生成报告和图表

通过`plot_*`系列函数生成分析图表

### 无参分析图表

以下是无参分析中生成的主要图表及其意义：

#### Fastq_Summary_Table

无参分析得到的表格（对应文件fastq_overall_stat.txt）
| Total_reads | Total_bases | Total_bases |Average_read_quality | Read N50 | Average_read_length |<1kb read proportion|<2kb read proportion|<5kb read proportion|<10kb read proportion|<50kb read proportion|
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| 	250 | 	3709410 |50.92 |29.10|	14783|	14837.64|0.00|0.00|0.00|0.00|1.00|


#### Base Quality Distribution
（对应文件read_head_quality.png、read_tail_quality.png）  
这两张图展示了每个碱基位置的平均质量值分布情况。x轴表示从5'端或3’端起始的相对位置，y轴表示该位置所有reads的平均质量值。

![Base Quality Distribution](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/length_and_quality/qc_ref_free_head_qua.png)
![Base Quality Distribution](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/length_and_quality/qc_ref_free_tail_qua.png)

#### Cumulative Base Fraction
（对应文件cumulative_plot.png）  
这张图展示了读取长度的累积碱基分数分布情况。将所有reads按长度从长到短排序，y轴表示累计长度占总碱基数的比例，x轴表示此时最短的read长度。虚线表示总碱基数50%的位置。

![Cumulative Base Fraction](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/length_and_quality/cumulative_plot.png)

#### Quality_Distribution_Across_Read
（对应文件quality_distribution_across_read.png）  
此图展示了reads在相对位置的质量值分布。横坐标表示reads的百分比位置，纵坐标表示所有reads在该百分比位置碱基的平均质量值。

![quality_distribution_across_read](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/length_and_quality/quality_distribution_across_read.png)

#### Read Quality Distribution
（对应文件quality_distribution.png）  
此图展示了reads质量值的分布情况。横坐标表示reads的质量值，纵坐标表示具有该质量值的reads数量。

![Read Quality Distribution](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/length_and_quality/quality_distribution.png)

#### Read Length Distribution
（对应文件length_distribution.png ）  
这张图展示了读取长度的分布情况。横坐标表示read长度，纵坐标表示具有该长度的reads数量。

![Read Length Distribution](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/length_and_quality/length_distribution.png)

#### Read Length vs Quality
（对应文件read_length_vs_quality.png ）  
这张图展示了读取长度与质量值的关系。横坐标表示read长度，纵坐标表示质量值。颜色深浅表示该位置reads的密度，密集度越高颜色越深。

![Read Length vs Quality](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/length_and_quality/read_len_vs_q.png)

### Read Content Metrics

#### Base Content in the end
（对应文件head_base_content.png、tail_base_content.png）  
这两张图展示了reads末端各种碱基的占比。横坐标表示从末端起始的位置，纵坐标表示各碱基的比例。
![head_base_content](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/read_content/head_base_content.png)
![tail_base_content](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/read_content/tail_base_content.png)

#### Per-read GC Content
（对应文件reads_gc.png ）  
这张图展示了每个读取的GC含量分布情况。横坐标表示GC含量百分比，纵坐标表示具有该GC含量的reads数量。此图的主要目的是观察reads的GC含量分布趋势。
![Per-read GC Content](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/read_content/reads_gc.png)

#### Homopolymer Lengths
（对应文件homo_len_dis.png ）  
这张图展示了Homopolymer长度的分布情况。横坐标表示从reads末端起始的位置，纵坐标表示在该位置各种homopolymer的累计长度。例如，如果read1中位置900-910是由A形成的polymer，则900到910位置的累积长度会增加10。
![Homopolymer Lengths](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/read_content/homopolymer_length_distribution.png)

#### Homopolymer Events
（对应文件homopolymer_event_distribution.png ）  
这张图展示了Homopolymer事件的分布情况。横坐标表示从reads末端起始的位置，纵坐标表示在该位置各种homopolymer的累计发生次数。例如，如果read1中位置900-910是由A形成的polymer，则900到910位置的事件数会增加1。
![Homopolymer Events](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/read_content/homopolymer_event_distribution.png)

#### Heteropolymer Lengths
（对应文件 heteropolymer_length_distribution.png）  
这张图展示了二聚体长度的分布情况。横坐标表示从reads末端起始的位置，纵坐标表示在该位置各种dimer的累计长度。例如，如果read1中位置900-910是由AT形成的polymer，则900到910位置的累计长度会增加10。
![Heteropolymer Lengths](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/read_content/heteropolymer_length_distribution.png)

#### Heteropolymer Events
（对应文件heteropolymer_event_distribution.png ）  
这张图展示了二聚体事件的分布情况。横坐标表示从reads末端起始的位置，纵坐标表示在该位置各种dimer的累计发生次数。例如，如果read1中位置900-910是由AT形成的polymer，则900到910位置的事件数会增加1。
![Heteropolymer Events](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/read_content/heteropolymer_event_distribution.png)

#### Homopolymer Frequency per 10kb
（对应文件homopolymer_frequency_per10kb.png ）  
这张图展示了每10kb区域内同源区的频率。横坐标表示homopolymer的长度，纵坐标表示不同种类homopolymer在每10kb内的发生次数。
![Homopolymer Frequency per 10kb](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/read_content/homopolymer_frequency_per10kb.png)

#### Heteropolymer Frequency per 10kb
（对应文件heteropolymer_frequency_per10kb.png ）  
这张图展示了每10kb区域内二聚体的频率。横坐标表示dimer的长度，纵坐标表示不同种类dimer在每10kb内的发生次数。

![Dimer Frequency per 10kb](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/read_content/heteropolymer_frequency_per10kb.png)

## 有参分析模块（alignment.py）
 
比对分析模块主要用于对BAM文件和参考基因组进行分析，包含以下功能：

### 错误统计

通过解析比对中的CIGAR操作，识别插入、缺失和错配的位置和序列。

### 对reads分正负链进行分析

### homopolymer和heteropolymer错误统计

### 比对覆盖度和GC含量计算

分析BAM文件的覆盖度、GC含量等信息，并生成相关的统计数据。

### 生成报告和图表

通过`make_plots`函数生成各类分析图表，并通过`organize_and_generate_html`函数生成HTML报告。

### 有参分析图表

以下是有参分析中生成的主要图表及其意义：

#### Bam_Table

基于参考基因组分析得到的表格  
（对应文件bam_info.txt）  
| Total_reads | Unmapped_reads | Secondary_alignment_reads |Supplementary_alignment_reads | Forward_strand_reads | Reverse_strand_reads |Mismatch_count|Mismatch_error_rate(percent)|Deletion_count|Deletion_error_rate(percent) |Insertion_count|Insertion_error_rate(percent)|Overall_error_count|Overall_error_rate(percent)|
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| 4981 | 97 |0 |184|2573|2408|133232|1.36|334018|3.40|124587|1.27|591837|6.02|

#### Chromosome Coverage with Separation
（对应文件whole_genome_coverage.png）  
此图展示了基因组各染色体的覆盖情况，每条染色体占一行，横坐标是染色体位置（以Mb为单位），纵坐标代表该位置的测序深度。图中使用颜色区分不同染色体，以帮助识别高覆盖和低覆盖区域，评估数据的完整性和均匀性。

![Chromosome Coverage with Separation](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/error_and_bias/whole_genome_coverage.png)

#### GC Content Distribution
（对应文件gc_distribution.png ）  
此图展示了查询序列和参考序列的GC含量分布情况。横坐标是GC含量的百分比，纵坐标是该GC含量区间的密度，图中对比了查询序列和参考序列的GC含量分布，帮助评估数据的一致性和偏好性。

![GC Content Distribution](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/error_and_bias/gc_distribution.png)

#### GC Content vs Coverage
（对应文件gc_vs_coverage.png）  
此图展示了GC含量与覆盖深度之间的关系。横坐标是基因组区间的GC含量百分比，纵坐标是这些区间的测序深度。图中虚线表示平均覆盖深度，颜色深浅表示数据点的密度分布，边缘的直方图分别表示GC含量区间和覆盖深度区间的分布数量。

![GC Content vs Coverage](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/error_and_bias/gc_vs_coverage.png)

#### Genome_Fraction_Coverage
（对应文件Genome_Fraction_Coverage.png）  
此图展示了基因组在不同覆盖深度下的区域所占比例。横坐标是覆盖深度，纵坐标是达到该覆盖深度的基因组比例，帮助评估测序数据的覆盖度和均匀性。

![Genome_Fraction_Coverage](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/error_and_bias/Genome_Fraction_Coverage.png)

#### Per-read Identity
（对应文件per_read_error.png）  
此图展示了每个read的比对准确率分布情况。横坐标是read比对到参考基因组的一致性百分比，纵坐标是具有该一致性的reads比例。此图帮助评估读取的比对准确性。

![Per-read Identity](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/error_and_bias/per_read_error.png)

#### Overall Error Rates
（对应文件overall_error_rate.png ）  
此图展示了不同类型错误（插入、缺失、错配）的整体错误率分布。横坐标是不同错误类型（插入、缺失、错配），纵坐标是百分比错误率，帮助用户了解不同错误类型在总体错误中的比例。

![Overall Error Rates](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/error_and_bias/overall_error_rate.png)

#### Indel Sizes
（对应文件indel.png ）  
此图展示了插入和缺失错误的大小分布情况。横坐标是插入或缺失的长度（bp），纵坐标是该长度的插入或缺失错误在所有插入或缺失错误中的比例。图中使用不同颜色区分插入和缺失错误。
![Indel Sizes](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/error_and_bias/indel.png)

#### Substitution Errors
（对应文件substitution_error_profile.png ）  
此图展示了替换错误的分布情况。纵坐标是不同种类的替换（如A→G，C→T等），横坐标是每种替换发生的错误率（百分比），帮助用户了解不同类型替换错误的发生频率。

![Substitution Errors](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/error_and_bias/substitution_error_profile.png)

#### Homopolymer Errors
（对应文件homo_error_overall.png、homo_error_subplot.png ）  
此图展示了同源区长度的误差分布，帮助用户识别特定长度的同源区错误情况。横坐标是参考序列中同源区的长度，纵坐标是reads中对应位置的不同情况占比。黄色代表长度正确，蓝色系代表缺失，红色系代表插入，灰色代表复杂错误。单独的图是不区分同源区种类的总体错误，子图则是细分各个同源区种类的错误。

![Homopolymer Errors](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/homopolymer_and_dimer/homo_error_overall.png)
![Homopolymer Errors](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/homopolymer_and_dimer/homo_error_subplot.png)

#### Heteropolymer Errors
（对应文件dimer_error_overall.png、dimer_error_subplot.png ）  
此图展示了二聚体长度的误差分布，帮助用户识别特定长度的二聚体错误情况。横坐标是参考序列中二聚体的长度，纵坐标是reads中对应位置的不同情况占比。黄色代表长度正确，蓝色系代表缺失，红色系代表插入，灰色代表复杂错误。单独的图是不区分二聚体种类的总体错误，子图则是细分各个二聚体种类的错误。

![Heteropolymer Errors](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/homopolymer_and_dimer/dimer_error_overall.png)
![Heteropolymer Errors](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/homopolymer_and_dimer/dimer_error_subplot.png)

#### Homopolymer Errors Heatmap
（对应文件homo_heatmap_overall.png、homo_heatmaps_subplot.png）  
此图展示了同源区长度的误差分布热图，帮助用户识别特定长度的同源区错误情况。横坐标是查询序列中的同源区长度，纵坐标是参考序列中的同源区长度，颜色深浅表示错误率高低。单独的图是不区分同源区种类的总体错误，子图则是细分各个同源区种类的错误。

![Homopolymer Errors](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/homopolymer_and_dimer/homo_heatmap_overall.png)
![Homopolymer Errors](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/homopolymer_and_dimer/homo_heatmaps_subplot.png)

#### Heteropolymer Errors Heatmap
（对应文件dimer_heatmap_overall.png、dimer_heatmaps_subplot.png ）  
此图展示了二聚体长度的误差分布热图，帮助用户识别特定长度的二聚体错误情况。横坐标是查询序列中的二聚体长度，纵坐标是参考序列中的二聚体长度，颜色深浅表示错误率高低。单独的图是不区分二聚体种类的总体错误，子图则是细分各个二聚体种类的错误。

![Heteropolymer Errors](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/homopolymer_and_dimer/dimer_heatmap_overall.png)
![Heteropolymer Errors](https://github.com/CycloneSEQ-Bioinformatics/Bamboo/blob/main/images/homopolymer_and_dimer/dimer_heatmaps_subplot.png)

## 总结

通过这些模块的协同工作，用户可以高效地对基因组数据进行全面分析，并生成详细的报告。这些功能和图表能够帮助用户更好地理解和评估其测序数据的质量和覆盖情况，为后续的分析和研究提供重要参考。
