# About Me :pushpin: 
## Name and Contact Information :bust_in_silhouette: 
**Name:** Bakshinder Pal Singh  
**College:** [Indian Institute of Technology, Delhi](http://www.iitd.ac.in)  
**Email:** <bakshinderkhalsa@gmail.com>  
**IRC Handle:** bakshinder at freenode.net  
**Github handle:** [bakshinder](https://github.com/bakshinder)  
**Postal Address:** C-19, Nilgiri Hostel, IIT Delhi, Hauz Khas, New Delhi, India - 110016  
**Mob No.:** +91-9464994572


## Biographical Information :smile: 
Hey readers! I am a Senior Postgraduate at IIT Delhi, India and is very inquisitive in tinkering Neural Networks to broad impact areas, taking a hunch at solving human-centered intricate puzzles like Cancer or Alzheimer's and also equip myself habitually with state-of-art research happening in this scope. I thus see myself eventually closer by extracting truly relevant features from my GSoC'16 experience. 
### Related Work :zap: 
My relevant work related to Deep Learning includes:
* Analyzing fMRI data to map Brain's Functional Connectivity through Auto-Encoders & Hidden Markov Model using TensorFlow.  
* Product Retrieval through GoogLeNet Transfer Learning deployed in Realtime adAPtive detecTOR ([RAPTOR](http://raptor.berkeleyvision.org/)) using Theano.  

# About the Project :book: 
Various Regulatory Elements perform an essential role in DNA transcription and thus contribute immensely in modulating protein expression along-with triggering epigenetic pathways for disease causality mechanisms as demonstrated in [ENCODE](http://www.nature.com/nature/journal/v489/n7414/full/nature11247.html) project. Ascribing regulatory elements to certain sequence motifs may depend on several Genomic and Epigenomic data inputs like DNA Sequence, Nucleosome Positioning, Transcription Factors, DNA Accessibility, Histone Modifications, DNA Methylation, RNA expression and Chromatin States primarily based on [International Human Epigenome Consortium](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3630389/).

## Problem Description and Motivation :lock: 
Using Histone Marks and DNaseI data has already been employed as segmentation paradigm for TF binding in [ChromHMM](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3577932/) and [Segway](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3340533/) and determining chromatin modifications. Several work like [DeepBind](http://www.nature.com/nbt/journal/v33/n8/full/nbt.3300.html), [DeepSEA](http://www.nature.com/nmeth/journal/v12/n10/full/nmeth.3547.html), [Basset](http://biorxiv.org/content/early/2016/02/18/028399) and [DanQ](http://biorxiv.org/content/biorxiv/early/2015/12/20/032821) and a more recent one [Chromputer](https://simons.berkeley.edu/talks/anshul-kundaje-03-08-16) have sufficiently tackled the difficulty in marking chromatin states, TF Binding and Regulatory Elements Identification using [DeepLIFT](https://www.youtube.com/watch?v=2vpKB3j-OY0), all based on deep convolutional neural networks.

It has already been proved [Deep Convolutional Recurrent Neural Networks with Long Short-Term Memory](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=6638947&tag=1) have surpassed gains than any other algorithm in both Audio and Visual Recognition tasks and research in this project provides semantic<sup>[see underlying data-structure](#context-based-data-structure)</sup> data-structure and (still uncharted) opportunity for application. So, an Open-source collaborative **DeepRIG pipeline** is proposed to predict Chromatin State, TF binding and other regulatory elements utilizing [Deep Convolutional Bi-directional Long Short-Term Memory](http://www.cs.toronto.edu/%7Egraves/asru_2013.pdf) framework to get meaningful inferences.

## Implementation Plan :unlock: 
Keeping the project modular comes handy in implementation.  
### Deep ConvRNN with LSTM for ATAC-Seq and DNA Sequence
Creating convolutional recurrent neural network with Long Short-Term Memory<sup>[see underlying decision](#deep-bidirectional-lstms)</sup> Framework for ATAC-Sequence and DNA Sequence will be the essential underlying step and will set the groundwork for integrating various genomic and epigenomic databases and thus improve prediction probability of DNA accessibility and histone marks. Recurrent state machines have been excellent at extracting long-range contextual information from sequential data and Deep ConvRNN with Bi-directional LSTMs provides an efficient convolutional framework for implementing and training Recurrent Neural Networks(RNNs). 

Applying one-hot encoding for each ATGC to DNA Sequence (being similar to PWM) and thus applying Convolution and Pooling and Re-LU Layers to extract broad features as in DeepBind. Similarly using CTCF state ATAC-Seq and Fraglen plotted around accessible binding site to get [Position Aware V-plots](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3215028/) to extract features, We can combine both these in [Multi-Modal](http://machinelearning.wustl.edu/mlpapers/paper_files/ICML2011Ngiam_399.pdf) [Multi-Task](http://www.cs.cornell.edu/~caruana/mlj97.pdf) Learning to get different Chromatin States and TF binding. By incorporating one-hot encoding for each ATGC, a 4-row matrix for DNA-Seq is create for convolutional layers which are best for extracting features from 2D images and thus combining both ATAC-Seq and DNase-Seq for training and classification a two mode learning module is instituted with outputs being multiple tasks like labeling histone marks and chromatin states.  


### Integrating other datasets like DNase-Seq+MNase-Seq and ChIP-Seq
With higher signal to noise ratio than ATAC-Seq, DNase-Seq and MNase-Seq combined will yield better results and prediction accuracy improvement along with DNA-Seq. Also incorporating ChIP-Seq data to improve upon chromatin accessibility markers for better enriched model. Performance metric being both Area under Curve (AUC) for Classification and Area under Precision-Recall Curve (PR AUC) with the latter being more important.

### DeepRIG Framework :chart_with_upwards_trend: 
Creating a framework for varied data inputs into our pipeline to foster open-source multiple training sources to identify motifs and sequence grammars and retrieve information about Chromatin state and naming this as DeepRIG framework.  

Proposed DeepRIG pipeline is
![Proposed convolutional RNN Framework with LSTM.](https://github.com/bakshinder/DeepRIG/blob/master/deepRNNframework.png)

## Design Decisions :key: 
### Context-based Data Structure
Genomic and Epigenomic Data provides an excellent amalgamation of complex interdependent phenomena with specific DNA sites serving as triggers for epigenetics to modify gene function as:  
 1. Long-Range Transcription Factors being generally located thousand of base-pairs away from genes they regulate and amount of non-coding DNA being 95% makes the mapping a lot more intricate making LSTMs a lot worthy.  
 1. Enormous High throughput DNA sequencing data availablity signifying epigenome's big play giving convolutional part in neural network to extract meaningful patterns with low noise to signal ratio.  
 1. Different Epigenomic Data registry from PBMs, RNAcompete and HT-SELEX leading to very high affinity sequences making recurrent neural machines to devise states and information learning between them more enriched.    

### Deep Bidirectional-LSTMs
More powerful in forward-backward context understanding, [Deep Bidirectional-LSTMs](http://www.cs.toronto.edu/~graves/asru_2013.pdf) preserves sequential grammar and motif tagging robustly. As TF effect binding activity thousands of base-pairs to right or left thus making bidirectional and &plusmn;1000bps in our recurrent state machine quite useful. And Recurrent Neural Networks with Long Short-Term Memory also try to remember for arbitrary time making motif tagging quite robust in DeepRIG model but we can train different models with variations in this case.  



### DeepRIG Structure
Epigenetics aspects being assayed has many different components which are contributing factors in transcription which can be integrated as different verticals along with **DNA Sequence**:
* **Histone Modifications**: Integrated through ChIP-Seq module playing integral role in DeepRIG framework.  
* **DNA Methylation**: Integrated through multiple options like Whole Genome Bisulphite-Seq, RRBS, MeDIP-Seq and MRE-Seq during later stages as sufficient data becomes available. 
* **Chromatin Accessibility**: Utilizing DNase-Seq, MNase-Seq and ATAC-Seq with various epigenomic data and testing to build efficiency and thus contributing primarily in making up *multi-socket like* DeepRIG structure.  
* **Gene Expression**: RNA-Seq and expression arrays could be explored as possible integration later.  
* **Small RNA Expression**: smRNA-Seq miRNA mapping with whole DNA after being properly established in literature and thus can be further incorporated into DeepRIG later.  

Being very complex problem in its makeup and by providing structure to different possible contributing factors in our understanding of Genome, a solution could thus be comprehended in proposed DeepRIG structure by segregating into different contributing verticals.

## Timeline :date: 
**Week 1:** April 22 - April 28  
Community Bonding and chalking out project related resources like GPU cluster and other details. Loading testing system with Deep Learning modules like Tensorflow and making it ready.

**Week 2-3:** April 29 - May 12  
Familiarize myself with available DeepBind and DeepSEA code-bases and also Segway and ChromHMM for its importance in test and validation of our DeepRIG module. Doing Self-coding before official coding period starts and laying out RNN layers groundwork with different parameters in layer structure to test during training RNN.

**Week 4:** May 13 - May 20  
Doing self coding to create 1hot encoding classifier for DNA Sequence and create basic Deep RNN framework to build upon further. Training DNA Sequence to get PWM-like structure and comparing the two.

**Week 5-6:** May 22 - June 4  
Official coding period starts. Testing the 1hot-encoding DNA framework and creating a similar ATAC-Seq V plot framework and test upon different settings in our RNN framework with differing number of convolutional and pooling layers to test accuracy.

**Week 6-7:** June 5 - June 18  
Integrating both frameworks and evaluating against DeepBind and DeepSEA to compare test accuracy. Creating a structure in our DeepRIG model to foster collaboration.

**Week 8:** June 19 - June 25  
Creating modules, code documentation and pushing stuff to Github for Midterm Evaluation. Testing and Packaging the stuff for possible code-breaks and different systems.

**Week 9-10:** June 26 - July 9  
Incorporating DNase-Seq and MNase-Seq data to check for improved accuracy by creating a parallel pipeline for processing DNase-Seq and MNase-Seq data. Tweaking with DeepRIG framework and checking for boost in accuracy with both ATAC-Seq and DNase-Seq+MNase-Seq.

**Week 11-12:** July 10 - July 23  
Testing bigger framework for processing DNase-Seq and MNase-Seq data along with rest. Creating socket-like module to integrate different relevant datasets resulting in final features to be used in Fully Connected Layers with special care to align data and extract features for final Chromatin state prediction.

**Week 13-14:** July 24 - August 6  
Extending the project to different functional variants finding using QTL, GWAS and rare variants and other databases like HT-SELEX, PBM, RNAcompete, ChIP-Seq, FAIRE-Seq, EMBL, MEME, DEG and SNPedia for possibility.

**Week 15-16:** August 7 - August 20  
Final Testing against available modules to report boost in accuracy and possible integration with other Ensembl codes. Final Code Packaging and Documentation and pushing changes. Preparing for possible publication.


# Deliverables :outbox_tray: 
DeepRIG Framework with focus on open-source multiple data input collaboration tool to mark motifs based on Chromatin state and other regulatory elements helping in better understanding gene regulation and improved drug targeting for infected cells.


## Benefits to Community :octocat: 
A Deep Learning framework trained on available Genomic and Epigenomic datasets can be used as to study in Gene Expression and Regulation to study underlying mechanisms in disease for better understanding and finding cure. A diverse module incorporating different sequencing data sources will be robust in its prediction motifs and sequence grammars. It will also be useful Cancer researchers for formulating better gene targeting medicines by providing an open source collaborative tool and easier in use.

Link to active documentation wiki is maintained at [DeepRIG Wiki](https://github.com/bakshinder/DeepRIG/wiki).