# About Me :pushpin: 
## Name and Contact Information :bust_in_silhouette: 
**Name:** Bakshinder Pal Singh  
**College:** [Indian Institute of Technology, Delhi](http://www.iitd.ac.in)  
**Email:** [bakshinderkhalsa@gmail.com](mailto:bakshinderkhalsa@gmail.com)  
**IRC Handle:** bakshinder at freenode.net  
**Github handle:** [bakshinder](https://github.com/bakshinder)  
**Postal Address:** C-19, Nilgiri Hostel, IIT Delhi, Hauz Khas, New Delhi, India - 110016  
**Mob No.:** +91-9464994572


## Biographical Information :smile: 
Hey readers! I am a Senior Postgraduate at IIT Delhi, India and is very inquisitive in tinkering Neural Networks to broad ranging areas. I work on dual boot system with Mac OS X and Ubuntu 14.04 LTS with TensorFlow, Theano and Caffe frameworks with both C++ and Python bindings with CUDA and cuDNN optimizations.

### Related Work :zap: 
My relevant work related to Deep Learning includes:
* Analyzing fMRI data to map Brain's Functional Connectivity through Auto-Encoders & Hidden Markov Model using TensorFlow.  
* Product Retrieval through GoogLeNet Transfer Learning deployed in Realtime adAPtive detecTOR ([RAPTOR](http://raptor.berkeleyvision.org/)) using Theano.  

# About the Project :book: 
Various Regulatory Elements forms an essential role in DNA transcription and thus contribute immensely in protein expression and thus making 80% genome useful for disease causality mechanisms as demonstrated in [ENCODE](http://www.nature.com/nature/journal/v489/n7414/full/nature11247.html) project. Ascribing regulatory elements to certain sequence motifs may depend on several Genomic and Epigenomic data inputs like DNA Sequence, Nucleosome Positioning, Transcription Factors, DNA Accessibility, Histone Modifications, DNA Methylation, RNA expression and Chromatin States primarily based on [Epigenome Roadmap](http://www.nature.com/nature/journal/v518/n7539/full/nature14248.html).

## Problem Description and Motivation :lock: 
Using Histone Marks and DNaseI data has already been employed as foot-printing strategy for TF binding in [ChromHMM](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3577932/) and [Segway](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3340533/) and determining chromatin states. Several work like [DeepBind](http://www.nature.com/nbt/journal/v33/n8/full/nbt.3300.html), [DeepSEA](http://www.nature.com/nmeth/journal/v12/n10/full/nmeth.3547.html), [Basset](http://biorxiv.org/content/early/2016/02/18/028399) and [DanQ](http://biorxiv.org/content/biorxiv/early/2015/12/20/032821) and a more recent one [Chromputer](https://simons.berkeley.edu/talks/anshul-kundaje-03-08-16) have sufficiently tackled the difficulty in marking chromatin states, TF Binding and Regulatory Elements Identification using [DeepLIFT](https://www.youtube.com/watch?v=2vpKB3j-OY0).

It has already been proved [deep convolutional RNNs with LSTM](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=6638947&tag=1) have surpassed gains than any other algorithm in both Audio and Visual Recognition tasks and the research in this project provides apt kind of data structure and (still uncharted) opportunity for application.

## Implementation Plan :unlock: 
Deploying various parts of this project will be in steps and progressing further will be based on accuracy metric obtained against available Deep Learning based models like DeepBind, DeepSEA, Basset, DanQ and Chromputer.
### Deep ConvRNN with LSTM for ATAC-Seq and DNA Sequence
Creating convolutional recurrent neural network with Long Short-Term Memory Framework for ATAC-Sequence and DNA Sequence will be the essential underlying step and will set the groundwork for integrating various genomic and epigenomic databases and thus improve prediction probability of DNA accessibility and histone marks.

Applying 1hot-encoding to DNA Sequence (being similar to PWM) and thus applying Convolution and Pooling and Re-LU Layers to extract broad features. Similarly using CTCF state ATAC-Seq and Fraglen plotted around accessible binding site to get [Position Aware V-plots](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3215028/) to extract features, We can combine both these in [Multi-Modal](http://machinelearning.wustl.edu/mlpapers/paper_files/ICML2011Ngiam_399.pdf) [Multi-Task](http://www.cs.cornell.edu/~caruana/mlj97.pdf) Learning to get different Chromatin States and TF binding. 
### Integrating other datasets like DNase-Seq+MNase-Seq
With higher signal to noise ratio databases like DNase-Seq and MNase-Seq combined, We can check if our approach yields better results and prediction accuracy improves. Also incorporating ChIP-Seq and FAIRE-Seq data to improve upon chromatin accessibility markers for better enriched model.

### DeepRIG Framework :chart_with_upwards_trend: 
Creating a framework for varied data inputs into our pipeline to foster open-source multiple training sources to identify motifs and sequence grammars and retrieve information about Chromatin state and naming this as DeepRIG framework.  

Proposed DeepRIG pipeline is
![Proposed convolutional RNN Framework with LSTM.](https://github.com/bakshinder/DeepRIG/blob/master/deepRNNframework.png)

## Design Decisions :key: 

## Timeline :date: 
**Week 1:** April 22 - April 28  
Community Bonding and chalking out project related resources like GPU cluster and other details. Loading system with Deep Learning modules like Tensorflow.

**Week 2-3:** April 29 - May 12  
Familiarize myself with available DeepBIND and DeepSEA code-bases and also Segway and ChromHMM for its importance in test and validation of our DeepRIG module. Doing Self-coding before official coding period starts and laying out RNN layers groundwork with different parameters in layer structure to test during training RNN.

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