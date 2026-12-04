<h1 align="center">IPECC | Side Channel Analysis</h1>

<div align="center">
  <img src="./assets/banner.png" width="50%">
  <p>Collection of scripts to perform a complete side-channel analysis flow on <a href="https://github.com/ANSSI-FR/IPECC/">IPECC</a> electromagnetic (EM) traces, based on the open-source library <a href="https://scalib.readthedocs.io/">SCALib</a>, related to the research paper <b>IPECC: an Open-Source Side-Channel Resistant ECC Hardware Accelerator</b>, published in the journal <a href="https://tches.iacr.org/">TCHES</a> 2027 issue 1.</p>
  <p>Datasets available via: <br>
    <a href="https://www.data.gouv.fr/datasets/ascad-ipecc"><img src="https://img.shields.io/badge/ASCAD_IPECC-FFFFFF" alt="ASCAD IPECC"></a>
  </p>
</div>


_**Authors :** Benoît GÉRARD (ANSSI), Malek SFAXI (NinjaLab), Victor LOMNÉ (NinjaLab)_

## Contents
- [About](#about)
- [Requirements](#requirements)
- [Quickstart](#quickstart)
- [Setup](#setup)
- [Datasets Details](#datasets-details)
- [Datasets Access](#datasets-access)
    - [Datasets Download](#datasets-download)
    - [Datasets Integrity](#datasets-integrity)
    - [Datasets Decompression](#datasets-decompression)
    - [Datasets Subsets Concatenation](#datasets-subset-concatenation)
- [Usage](#usage)
- [Features](#features)
- [Demonstration](#demonstration)
- [Citation](#citation)

<!-- <p align="justify"> -->


## About 
This work encompasses:
- **ASCAD IPECC:** public EM scalar multiplication side-channel datasets acquired on several IPECC security configurations, released through [ASCAD IPECC](https://www.data.gouv.fr/datasets/ascad-ipecc), intended as a common benchmark for side-channel evaluation.
- **The repository itself:** a reproducible side-channel analysis flow built on [SCALib](https://scalib.readthedocs.io/), covering leakage assessment (SNR), trace splitting and resynchronization, and template attacks.

> **Note.** We encourage everyone to attempt to break the protected configurations using the provided datasets. The demonstration below is only a first attack, targeting the Level 3.1.

## Requirements 
### Native Installation
<p align="justify">
To run the provided scripts, you need a computer running Python3 on Linux (tested with Debian 13.7 / Ubuntu 24.04.5 LTS and 26.04.1 LTS with Python versions 3.10 to 3.14) or MacOS (tested with MacOS TAHOE 26.6.2 with Python version 3.15). Furthermore, you need to install the following packages:
</p>

**Linux**
```bash
sudo apt install git python3 pip wget make
```

**MacOS**
```bash
brew install git python3 wget hdf5 make
``` 

### Docker

If you would like to test the scripts using Docker, ensure you have `wget` (to download the datasets) and Docker installed and running (by following [Docker official documentation](https://docs.docker.com/engine/install/) & [Docker Post-Installation Setup](https://docs.docker.com/engine/install/linux-postinstall/)). 


## Quickstart
If you wish to directly test the scripts, you can achieve that using the following.
Otherwise, if you wish to dig deeper into the details of this work, please take a look at the following sections.


>[!IMPORTANT]
> You need at least $130GB$ of free disk space. More generally, if you download, decompress and run the SCA flow on $n$ subsets of one dataset, you will need at least $n \times 65GB$ of free disk space.

<p align="justify">
The script <code>test_level3-1.sh</code> is an all-in-one script which installs the required dependencies, downloads the two first subsets of the dataset corresponding to <a href="#level3-1">Level 3.1</a>, and runs the SCA scripts using them directly. All you need is to run the following shell commands (choose the usage mode local or docker, default is local):
</p>


**Linux**
```bash
git clone https://github.com/NinjaLabFr/evaluation-SCA-IPECC
cd evaluation-SCA-IPECC
make demo-<local|docker> # equivalent to bash test_level3-1.sh <local|docker>
```

**MacOS**
```bash
git clone https://github.com/NinjaLabFr/evaluation-SCA-IPECC
cd evaluation-SCA-IPECC
make demo-<local|docker> # equivalent to zsh test_level3-1.sh <local|docker>
```

That will execute the following flow :
```mermaid
flowchart LR
    A[("ASCAD IPECC  <br/> Level 3.1  <br/> subsets 0-1")] -->|make link| B["Virtual HDF5<br>(Concatenated subsets)"]
    B -->|make kappas| C["Compute κ, κ'<br/>(.npy)"]
    C -->|make splitting| D["Aligned Subtraces"]
    D -->|make snr| E["SNR Leakage"]
    D -->|make attack| F["LDA Template Attack"]
```

## Setup
You will need to install the required Python libraries, namely `ECUtils`, `H5Py`, `Jupyter`, `NumPy`, `Matplotlib` and `SCALib`. 
<!-- </p> -->

**Linux & macOS**
```bash
python3 -m venv IPECCenv && source IPECCenv/bin/activate
pip install -r requirements.txt
```

Otherwise, if you prefer using Docker, refer to [this section](#docker-usage).

## Datasets Details

<p align="justify">
We provide 11 datasets, each one containing 900 EM traces of scalar multiplication computed over the elliptic curve <a href="https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000024668816">FRP256v1</a>. In the table below, we detail the security configurations of the 11 datasets showcasing the different countermeasures enabled for each dataset. Each line of the table corresponds to one of the 11 configurations / datasets. 

Each level has a default configuration and additional ticks indicate extra features enabled on top of it.
A cell with a green checkmark (✅) conveys that the corresponding countermeasure is activated for the considered configuration / dataset. The ❌ indicates that the countermeasure is disabled by default.
</p>

<!-- <p align="center">
<img src="./assets/datasets.png" width=75%>
</p> -->


| Countermeasure   | Level 1.0 | Level 1.1 | Level 1.3 | Level 2.0 | Level 2.1 | Level 2.2 | Level 2.3 | Level 3.0 | Level 3.1 | Level 3.2 | Level 3.3 |
|:-----------------|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|
| Shift Register   | ❌        | ❌        | ❌        |           |  ✅       | ✅        | ✅        |          |  ✅        | ✅        | ✅        |
| XY Shuffling     |           | ✅        | ✅        |           |           | ✅        | ✅        |           |           | ✅        | ✅        |
| Memory Shuffling |           |           | ✅        |           |           |           | ✅        |           |           |           | ✅        |

Each provided dataset contains information about the setup, and for each scalar multiplication:
- the corresponding $X$ affine coordinate value of a random point $P$,
- the corresponding $Y$ affine coordinate value of a random point $P$,
- the corresponding $k$ scalar value of $k.P$,
- the corresponding $\phi$ value,
- the corresponding scalar multiplication EM trace,

The content is detailed in the notebook `1_dataset_presentation.ipynb`.  
<!-- ![alt text](image-2.png) -->


## Datasets Access

<p align="justify">
As each of the 11 datasets contains 900 traces of length 150 million samples stored as <code>int16</code>, one dataset has a size of ~270GB. To facilitate their download, each one is split in 9 subsets encompassing 100 traces (with their corresponding inputs). You can execute the SCA flow on one or several subsets of one dataset.
</p>

---
### Datasets Download

You can test the scripts against (one of) the datasets available via [this link](https://www.data.gouv.fr/datasets/ascad-ipecc).

To download a specific dataset subset, you can use the bash oneliner:
```bash
# (replace `X` , `Y` and `N` in the dataset name) 
wget https://anssi.s3.sbg.io.cloud.ovh.net/ipecc/ipecc_level_<X>-<Y>_part_<N>.tar.zst
```

For example, to download the first subset of the dataset [Level 1.0](#level1-0) (only the first 100 inputs and traces of that dataset), you can use the following bash command:
```bash
wget -c https://anssi.s3.sbg.io.cloud.ovh.net/ipecc/ipecc_level_1-0_part_0.tar.zst  
```

>[!TIP]
> You can use the `-c` flag to resume an interrupted or partially downloaded file

To download all the subsets of one or several dataset(s), you can use the following bash commands:
```bash
# download the 9 subsets of Level 1.0 dataset at once:
wget https://anssi.s3.sbg.io.cloud.ovh.net/ipecc/ipecc_level_1-0_part_{0..8}.tar.zst

# download the 9 subsets of each of the three level 1 datasets at once:
wget https://anssi.s3.sbg.io.cloud.ovh.net/ipecc/ipecc_level_1-{0,1,3}_part_{0..8}.tar.zst

# download the 9 subsets of each of the four levels 2 and 3 datasets at once:
wget https://anssi.s3.sbg.io.cloud.ovh.net/ipecc/ipecc_level_{2,3}-{0..3}_part_{0..8}.tar.zst
```
---
### Datasets Integrity

Once downloaded, you can verify the dataset(s) integrity with (replace <dataset-directory> with the datasets directory):  
```sh
make verify DATA_DIR=<dataset-directory>
```

--- 
### Datasets Decompression

Extract the content using the following (replace `X` , `Y` and `N` in the dataset name with the part which you downloaded):

- Linux
```bash
tar -I zstd -xf ipecc_level_X-Y_part_N.tar.zst 

# To decompress several datasets at once
printf "%s " ipecc_level_X-Y_part_{M,N}.tar.zst | xargs -n 1 tar -I zstd -xf
``` 

(`-xf` extracts the archive file, `-I` selects the compression method but might not be supported on MacOS )

- MacOS 
```bash
tar -xf ipecc_level_X-Y_part_N.tar.zst

# To decompress several datasets at once
printf "%s " ipecc_level_X-Y_part_{M,N}.tar.zst | xargs -n 1 tar -xf
```

> **Note for MacOS users :** If `zstd` format is not recognized on your machine when decompressing, you can install it using `brew install zstd`

The dataset is an archive of type `.tar.zstd` (compressed with the [zstd](https://facebook.github.io/zstd/) tool) with a unique `ipecc_level_<X>-<Y>_part_<N>.h5` file inside.

--- 

### Datasets Subsets Concatenation

If you wish to use several subsets of the same dataset, you can concatenate them into one virtual dataset which you can use as argument in the following steps:

```bash
make link DATASET=out.h5 DATA_DIR=<dataset-directory> PARTS="<dataset-directory>/ipecc_level_1-0_part_0.h5 <dataset-directory>/ipecc_level_1-0_part_1.h5 ..."
```

> [!NOTE]
> **Docker usage:** If you would like to use Docker, you do not need to run this script locally.
> You can directly use the following command to link the datasets (replace `<dataset-directory>` and the subset names):
>
> ```bash
> make docker-link DATASET=out.h5 DATA_DIR=<dataset-directory> PARTS="<dataset-directory>/ipecc_level_1-0_part_0.h5 <dataset-directory>/ipecc_level_1-0_part_1.h5 ..."
> ```
> This produces `out.h5` on your host in `<dataset-directory>`, which you can use directly later.

## Usage

### Native Usage
The `Makefile` runs an example flow of the scripts. You can use the command:
```bash
make all DATASET=<dataset> DATA_DIR=<dataset-directory>
```
On a standard laptop, this script will run a couple of minutes before ending (using the provided parameters).

If you want to customize the parameters, [the section Demonstration](#demonstration) encompasses a complete example of usage for each script.

### Docker Usage
If you wish to use Docker, upon downloading (and concatenating) the datasets, please run the following command (and replace `<dataset-directory>` and `<dataset-name>` with the local dataset directory and the dataset filename respectively):

```bash
make docker-all DATASET=<dataset-name> DATA_DIR=<dataset-directory>
```

### Notebooks
You can also refer to the two following notebooks:
  - [`1_dataset_presentation.ipynb`](src/1_dataset_presentation.ipynb) presenting the dataset structure and content,
  - [`2_template_attack_on_kappas.ipynb`](src/2_template_attack_on_kappas.ipynb) which is a verbose version of the example flow.

Just launch from the virtual environment
```bash
jupyter notebook
```
and select the notebook in the opened browser.


<br>

## Features
The scripts are based on [SCALib](https://scalib.readthedocs.io/). 

1. `compute_kappas.py` computes:  
    <!-- <p align="center">

    > $\kappa = (k >> 1) \oplus \phi$
    >
    > $\kappa' = (k >> 1) \oplus (\phi << 1)$

    </p> -->

    <p align="center">
    <img src="./assets/image.png" width=70%> 
    </p> 

2. `splitting.py`:
    - splits the EM traces into the scalar multiplication iteration subtraces,
    - adds the corresponding inputs,
    - filter misaligned subtraces (optional),
    - saves the results in an HDF5 file.
3. `compute_snr.py` performs leakage assessment over the subtraces using SNR.
4. `template_attack.py` performs a template attack on the subtraces.
- `plot_traces.py` can be used to plot EM traces of any `.h5` file.

To facilitate usage, the Makefile exposes every script through a `make` target. Run `make help` (or just `make`) to see the full list:
```
Usage
  make <target> [DATASET=<name.h5>] [DATA_DIR=<dir>] [PARTS="<part_0.h5> <part_1.h5> ..."]

  Every command needs DATASET and DATA_DIR.
  Use PARTS only for make link / make docker-link (concatenate subsets into one virtual dataset).

  Defaults: DATASET=  DATA_DIR=  (PARTS required for link / docker-link)

Targets
  make all         Run the full SCA flow on DATASET_PATH
  make docker-all  Run the full SCA flow in Docker
  make kappas      Compute kappas
  make splitting   Split traces into DATA_DIR/subtraces.h5
  make snr         Compute SNR
  make attack      Run template attack
  make link        Concatenate subsets into DATASET_PATH (if needed)
  make docker-link Concatenate subsets into DATASET_PATH in Docker (if needed)
  make verify      Check dataset integrity against SHA256SUMS
  make demo        Run the level3.1 demo (local)
  make demo-docker Run the level3.1 demo (Docker)

Examples
  Full flow
    make all         DATASET=ipecc_level_1-0.h5 DATA_DIR=./datasets
    make docker-all  DATASET=ipecc_level_1-0.h5 DATA_DIR=./datasets

  Single steps
    make kappas    DATASET=ipecc_level_1-0.h5 DATA_DIR=./datasets
    make splitting DATASET=ipecc_level_1-0.h5 DATA_DIR=./datasets
    make snr       DATASET=ipecc_level_1-0.h5 DATA_DIR=./datasets
    make attack    DATASET=ipecc_level_1-0.h5 DATA_DIR=./datasets

  Concatenate subsets
    make link        DATASET=linked.h5 DATA_DIR=./datasets PARTS="./datasets/ipecc_level_1-0_part_0.h5 ./datasets/ipecc_level_1-0_part_1.h5"
    make docker-link DATASET=linked.h5 DATA_DIR=./datasets PARTS="./datasets/ipecc_level_1-0_part_0.h5 ./datasets/ipecc_level_1-0_part_1.h5"

  Verify dataset integrity
    make verify DATA_DIR=./datasets

  Demos
    make demo         (local)
    make demo-docker  (Docker)
```

## Demonstration
In this demonstration, we will create a directory `test_level3-1` in which we move our dataset and which will contain all the operations outputs.  

**Step 1: Generating $\kappa$ and $\kappa'$**  
The first step is to generate the inputs $\kappa$ and $\kappa'$ that are used instead of $k$ in the scalar multiplication (which implement the anti-ADPA countermeasure).

```
make kappas DATASET=ipecc_level_3-1_part_0.h5 DATA_DIR=test_level3-1

    ┌──────────────────────────────────────────┐
    |         Compute kappa and kappa'         |
    ╰──────────────────────────────────────────╯ 
    
Successfully processed 100 entries.
```
This will generate two new files `inputs_kappa.npy` and `inputs_kappaP.npy` in the directory `test_level3-1`.

**Step 2: Splitting & Resynchronization**

Given the fact that all our inputs are ready now, we split each scalar multiplication trace into 254 subtraces corresponding to the 254 iterations of each scalar multiplication, discard the first and last due to some specificities of these iterations and apply an additional filtering step for subtraces that are not aligned enough.
```
make splitting DATASET=ipecc_level_3-1_part_0.h5 DATA_DIR=test_level3-1

    ┌──────────────────────────────────────────┐
    |             Split and Resync             |
    ╰──────────────────────────────────────────╯                  
    
Writing patterns 
Writing patterns 14131/14131
```
This generates a file in the `test_level3-1` directory (option `-t`), named `subtraces.h5`, which corresponds to the sub-traces of the scalar multiplication iterations and their corresponding inputs. 

At the end of the script execution, you can notice the final subtraces number.

If you want to visualize the traces that you resynchronized (or any traces from the dataset or processed data), you can use the script `plot_traces.py`.
For instance, to view the resynchronized sub-traces from the second to the sixth (5 traces starting from offset 1), we can perform the following :

```bash
python3 plot_traces.py -f test_level3-1/subtraces.h5 -n 5 -o 1
```
This will create the PNG file `traces` in the local directory with the corresponding plot. 
<div style="width:75%; text-align: center; margin:auto;"> <img src="./assets/traces.png"> </div>

**Step 3: Leakage Assessment using SNR**

At this step, we will perform leakage assessment on each on the input bits.

```
make snr DATASET=ipecc_level_3-1_part_0.h5 DATA_DIR=test_level3-1

    ┌──────────────────────────────────────────┐
    |             SNR based on SCALib          |
    ╰──────────────────────────────────────────╯                  
        
Traces shape: (14131, 510000)
Inputs shape: (14131,)
Will process 14131 traces starting from index 0.
Processing subtraces 14000:14131

Max SNR for :
	scalar: 0.0013
	phi: 0.0013
	kappa: 0.0138
	kappa_prime: 0.0150

global max is for kappa_prime with 0.0150
2nd global max is for kappa with 0.0138
```
We will obtain a saved PNG corresponding to the SNR results. E.g. : 
<div style="width:75%; text-align: center; margin:auto;"> <img src="./assets/snr.png"> </div>

**Step 4: Template Attack using LDA**

Finally, given the SNR results, we perform a template attack on the inputs that display high SNR results.

1. We divide our dataset into two subsets : 80% dedicated to building the templates (training) and 20% to perform the predictions (testing).
2. Using the first subset, and based on the threshold that we set, we select Points Of Interest (PoIs) and perform a template attack (LDA). 
3. Finally, using these results, we predict the inputs of the testing subset, and compute our success rate (as the accuracy of the prediction)

```
make attack DATASET=ipecc_level_3-1_part_0.h5 DATA_DIR=test_level3-1

    ┌──────────────────────────────────────────┐
    |      Template attacks using SCALib       |
    ╰──────────────────────────────────────────╯                  
      

1. Perform SNR (to select POIs) 
Traces shape: (14131, 510000)
Inputs shape: (14131,)
Will process 11305 traces starting from index 0.
Processing subtraces 11000:11305
POIs: 4018


2. Build templates 
Processing subtraces 11000:11305

3. Predict 
Processing subtraces 13305:14131
Success rate: 86.91
```

## Citation
Please use the following to cite the code in this repository or the datasets provided :
```latex
% to cite the code of this repository
@misc{scaIPECC,
  title        = {{IPECC additional supplementary material for SCA evaluation}},
  author       = "{Benoît Gérard and Malek Sfaxi and Victor Lomné}",
  howpublished = "\url{https://github.com/NinjaLabFr/evaluation-SCA-IPECC}",
  year         = 2026,
}

% to cite the datasets
@misc{ASCADIPECC,
  title        = {{ASCAD IPECC}},
  author       = "{Benoît Gérard and Malek Sfaxi and Victor Lomné}",
  howpublished = "\url{https://www.data.gouv.fr/datasets/ascad-ipecc}",
  year         = 2026,
}
```