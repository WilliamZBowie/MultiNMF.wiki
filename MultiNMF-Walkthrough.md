## Running MultiNMF from command line

All code is contained within the MultiNMF folder. The script `run_MultiNMF.py` runs the program.

### Step 1: Preparing input files

All files for one run of MultiNMF must be reference correctly at runtime. For each sample of `N` cells and `G` genes, the following three files stored as tab-delimited txt format are required for MultiNMF:

- `expression.txt`, an `N`-by-`G` nonnegative-valued matrix of normalized single-cell expression profiles. This expression matrix must be appropiately preprocessed and normalized.
- `barcodes.txt`, a one collumn text file which represents a list of cell/spot identifiers no headers and in the same order as the row order of the expression.txt matrix.
- `morphology.tiff`, a image file of the respect capture area for the sample being anaylsized. Higher resolution leads to better results. 
- `barcodes.txt`, a two collumn text file which represents a list of cell/spot coordinates as x and y integer values with no headers and in the same order as the row order of the expression.txt matrix. Note the coordinates must align to pixels in the morphology image and have the correct 1 to 1 scale. 

### Step 2: Running MultiNMF

MultiNMF requires a few arguments to specify the input files and hyperparameters. Below is the table of the description of all arguments:

#### Input related parameters
| params | type | description | example |
|-|-|-|-|
| --view_files      | str | path to expression matrix or additional modalities of data | "./expression.txt" |
| --view_types      | str | specifies view types of inputted files | "expression" "morph" |
| --cell_coordinates| str | path to cell coordinate file | "coords.txt" |
| --cell_names      | str | path to barcode file | "barcodes.txt" |
| --image_file      | str | path to image file | "morph.tiff" |
| --output_dir      | str | path to output directory | "~/path/output/" |

#### Hyperparameters

| params | type | description | example |
|-|-|-|-|
| -K                      | int | Number labels of components to factorize views into | 15 |
| -k                      | int | Number of clusters to cluster components into | 15 |
| -k_init                 | int |Number of initializations for Kmeans | 10000 |
| -view_weights           | int |Weights to tune influence of individual views to overall consensus of clustering structure, recommended 0.01 per view | 0.01 0.01 |
| -size                   | int |Spot size for visualization plots | 20 |
| -color                  | str |String to specify seaborn color palette, see https://seaborn.pydata.org/tutorial/color_palettes.html | "husl" |
| -HMRF                   | bool | Boolean specifying whether to use optional HMRF smoothing | True |
| -normalize              | bool | Boolean specifying whether normalize MultiNMF by 95th percentile of component values | True |
| -rank_weight            | int | Weight of ranked_based clustering. Value recommended 0.995 or higher| 0.995 |
| -beta_range             | float | 'Specify range of number of rounds and increment values to be used for HMRF (start,end,step)| [0,10,0.5] |
| -HMRF_tolerance         | float | Tolerance threshold for HMRF | 1e-20 |
| -HMRF_init              | int |Number of initializations for HMRF | 10000 |

#### Command Line Implementaion
```
# Example Command Line prompt
python3 run_MultiNMF.py --view_files expression.txt --view_types expr --cell_coordinates coordinates.txt --cell_names barcodes.txt --image_file morph.tif --scale_factor 71 --output_dir ./Results --view_weights 0.01 0.01 --K 20 --k 10 --k_init 1000 --normalize True

```

#### Outputs
Below shows an example of the messages printed by MultiNMF. Briefly, they update the status of performed tasks, and print messages as the program runs. This includes: <br> <br>

1. Progress For Alexnet Models capture of image features <br>
2. Time elapsed for inner loops of MultiNMF algorithm per iteration and final runtime <br>
3. Status updates for pipeline utils such as clustering, plotting, creating image crops, ect. <br>
Example outputs for a sucessful run are as follows <br>
```
Creating Image Crops from Morphology Image
WARNING:tensorflow:From /home/zach/MultiNMF/Python/extract_image_features.py:74: The name tf.placeholder is deprecated. Please use tf.compat.v1.placeholder instead.

WARNING:tensorflow:From /opt/python/3.6.8/lib/python3.6/site-packages/tensorflow/python/ops/init_ops.py:1251: calling VarianceScaling.__init__ (from tensorflow.python.ops.init_ops) with dtype is deprecated and will be removed in a future version.
Instructions for updating:
Call initializer instance with the dtype argument instead of passing it to the constructor
WARNING:tensorflow:From /home/zach/MultiNMF/Python/alexnet.py:216: calling dropout (from tensorflow.python.ops.nn_ops) with keep_prob is deprecated and will be removed in a future version.
Instructions for updating:
Please use `rate` instead of `keep_prob`. Rate should be set to `rate = 1 - keep_prob`.
WARNING:tensorflow:From /home/zach/MultiNMF/Python/extract_image_features.py:84: The name tf.Session is deprecated. Please use tf.compat.v1.Session instead.

2023-09-14 11:28:55.420107: I tensorflow/core/platform/cpu_feature_guard.cc:142] Your CPU supports instructions that this TensorFlow binary was not compiled to use: AVX2 AVX512F FMA
2023-09-14 11:28:55.453970: I tensorflow/core/platform/profile_utils/cpu_utils.cc:94] CPU Frequency: 2700000000 Hz
2023-09-14 11:28:55.463851: I tensorflow/compiler/xla/service/service.cc:168] XLA service 0x7855e90 executing computations on platform Host. Devices:
2023-09-14 11:28:55.463891: I tensorflow/compiler/xla/service/service.cc:175]   StreamExecutor device (0): <undefined>, <undefined>
WARNING:tensorflow:From /home/zach/MultiNMF/Python/alexnet.py:125: The name tf.get_variable is deprecated. Please use tf.compat.v1.get_variable instead.

2023-09-14 11:28:58.054417: W tensorflow/compiler/jit/mark_for_compilation_pass.cc:1412] (One-time warning): Not using XLA:CPU for cluster because envvar TF_XLA_FLAGS=--tf_xla_cpu_global_jit was not set.  If you want XLA:CPU, either set that envvar, or use experimental_jit_scope to enable XLA:CPU.  To confirm that XLA is active, pass --vmodule=xla_compilation_cache=1 (as a proper command-line flag, not via TF_XLA_FLAGS) or set the envvar XLA_FLAGS=--xla_hlo_profile.
Vectorizing Image Crops
[████████████████████████████████████████████████████████████] 2433/2433

Finished 0...
Finished 1000...
Finished 2000...
Peforming MultiNMF
LogL =  4.6770009132492575e-07
Iteration 1 Finished
Elapsed time for NMF inner loop is 2.137432813644409 seconds.
Elapsed time for NMF inner loop is 2.249269723892212 seconds.
LogL =  2.1814422212148137e-07
Iteration 2 Finished
Elapsed time for NMF inner loop is 2.1550605297088623 seconds.
Elapsed time for NMF inner loop is 2.2627527713775635 seconds.
LogL =  2.1781314088482475e-07
Iteration 3 Finished
Elapsed time for NMF inner loop is 2.164116382598877 seconds.
Elapsed time for NMF inner loop is 2.309701442718506 seconds.
LogL =  2.1767326914162578e-07
.......
Total elapsed time is 178.54436993598938 seconds.
Finished MultiNMF Round 2
Round    1
Round    2
Round    3
Start ranking forward...
Done 0
Done 1000
Done 2000
Finished ranking forward...
Start ranking backward...
Done 0
Done 1000
Done 2000
Finished ranking backward...
Calculate mutual rank...
Calculate exponential transform...
Finished exponential transform...
Calculate dissimilarity...
Finished dissimilarity...
Start ranking forward...
Done 0
Done 1000
Done 2000
Finished ranking forward...
Start ranking backward...
Done 0
Done 1000
Done 2000
Finished ranking backward...
Calculate mutual rank...
Calculate exponential transform...
Finished exponential transform...
Calculate dissimilarity...
Finished dissimilarity...
Start ranking forward...
Done 0
Done 1000
Done 2000
Finished ranking forward...
Start ranking backward...
Done 0
Done 1000
Done 2000
Finished ranking backward...
Calculate mutual rank...
Calculate exponential transform...
Finished exponential transform...
Calculate dissimilarity...
Finished dissimilarity...
Performing Clustering
Finished Clustering
```

**MultiNMF_outs.npy:** File containing NMF factors and weights in matrix form for indivdual views and one joined consensus view <br>
**Morphology.npy:** Vectorized morphology matrix generated from image crops using AlexNet <br>
**Rank_Matrix.npy**: Rank matrix generated during HMRF <br>
**cluster_labels.txt**: Final Cluster labels returned in same order as barcodes.txt <br>
**image_crops_sample_coordinates.png**: An example png showing how coordinates align to original image <br>
**MultiNMF_Clusters.png**: Visualization of clustering labels overlaid on spatial coordinates <br>

#### Output Directory Structure
├─ **OUTDIR** <br>
│   ├──MultiNMF_outputs.npy<br>
│   ├──Morphology.npy.png<br>
│   ├──Rank_Matrix.npy<br>
│   ├──cluster_labels.txt<br>
│   ├──image_crops_sample_coordinates.png<br>
│   ├──MultiNMF_Clusters.png<br>
**│   ├── image_crops**<br>
│   │   ├──*barcode.png<br>
***│   │   ├── features***<br>
│   │   │   ├──*barcode.npy<br>
**│   ├── Visualized_Components**<br>
│   │   ├── Round {x} <br>
│   │   │   ├──MultiNMF_Components-Round{x}.png<br>