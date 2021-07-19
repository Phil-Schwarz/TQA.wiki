Week 1
19.04.
* Siyu Chen, Sabri Bektas, Philippe Schwarz
  - Read some papers about existing approaches to solve Question-Answering tasks. For example, the papers in the following.
    - [Reading Wikipedia to Answer Open-Domain Questions](https://arxiv.org/pdf/1704.00051.pdf)
    - [Multiple-Choice Question Answering](https://drive.google.com/file/d/15K3lgiYLHvUb1zKf8x_F8LwY9o5pQhQ6/view)
    - [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://www.aclweb.org/anthology/N19-1423/) 
    - [Bidirectional Attention Flow for Machine Comprehension](https://openreview.net/forum?id=HJ0UKP9ge)

---------
Week 2
26.04.
* Siyu Chen, Sabri Bektas, Philippe Schwarz
  - Get familiar with the QA task and the structure of [ARC dataset](https://allenai.org/data/arc)
  - Find out ideas and invent new ideas to improve the existing models for QA task
  - Decide using ideas from [ZeroQA paper](https://drive.google.com/file/d/15K3lgiYLHvUb1zKf8x_F8LwY9o5pQhQ6/view), i.e transfer learning for Question Answering task


---------
Week 3
03.05.
* Siyu Chen
  - Responsible for Document Reader part, i.e. fine-tuning on the different datasets with different models which are used for transfer learning model
  - Get the fine-tuning working on [OpenBook dataset](https://allenai.org/data/open-book-qa) with BertModel, AlbertModel and DistilBertModel using python library [transformers](https://huggingface.co/transformers/model_doc/albert.html#albertmodel) in [Google Colab](https://colab.research.google.com/notebooks/intro.ipynb#recent=true) with GPU support

* Sabri Bektas
  - Responsible for "Combiner" Neural Network (NN)
  - Investigating on different NN architectures for Question Answering amongst them [Multiple-Choice Question Answering](https://drive.google.com/file/d/15K3lgiYLHvUb1zKf8x_F8LwY9o5pQhQ6/view)
  - get to know different python libraries (pytorch, tensoflow, keras) and implement little tests
  - Playing around with LSTM Models and sketching first look of NN structure

* Philippe Schwarz
  - Responsible for Retriever
  - Get Unicluster access
  - Trouble installing pylucene for lucene-based TF-IDF search -> embedding-vector-space approach for quick fix to have something running
  - Implemented retriever on embedding-vector-space basis using UKPLab’s sentence transformer library to create embeddings, Spotify’s annoy library for indexing and cosine distance neighbor retrieval
  - embedding-vector-space retriever too slow for bigger tasks, will have to switch to elasticsearch

---------
Week 4
10.05
* Siyu Chen
  - Get the fine-tuning working on [RACE dataset](https://www.cs.cmu.edu/~glai1/data/race/) with AlbertModel using python library [transformers](https://huggingface.co/transformers/model_doc/albert.html#albertmodel) in [Google Colab](https://colab.research.google.com/notebooks/intro.ipynb#recent=true) with GPU support
  - Define the interface between Document Retriever part and Document Reader part together with Philippe Schwarz

* Sabri Bektas
  - started implementing combiner NN with LSTM layer
  - looked into ZeroQA approach for implementation and model details
  - played around with RNN Models
  - specified input shapes of training data for the NN
  - generated random test data to train NN

* Philippe Schwarz
  - Created Git Wiki/Projects
  - Trouble installing libraries and packages on unicluster -> support helped
  - Implemented Elasticsearch retriever using Haystack 
  - indexed arc corpus
  - defined Model interface for data retrieval
  - Created data for OB training (unicluster full, difficulties with 30 min dev partitions) (snapshot useful to switch to colab?)
  - defined NN interface (trouble with cuda splitting only part of the model inputs)


----------
Week 5
17.05
* Siyu Chen
  - Get the fine-tuning working in Google Colab with TPU support
  - Implement the basic pipeline for fine-tuning, checkpoints file saving, and checkpoints file loading
  - Fine-tuning on RACE dataset continuely

* Sabri Bektas
  - made changes on input shapes: created one big dict for the 4 possbile answers as input for NN
  - Trained NN with generated random test data to check input and outshapes of the model

* Philippe Schwarz
  - !!!!!!!!!!!!!!Have to add once back home on own PC, don't have my notes on my laptop!!!!!!!!!!!!!!!!!!!
  - Generate NN datasets for OB and Race (trouble with cuda)
  - Trouble creating snapshots


---------
Week 6
31.05.
University holidays
* Sabri Bektas
  - implemented preprocessing of input data retrieved from coop work of Siyu and Philippe
  - training frist time of the NN with usefull data
  - getting knowledge about BILSTM layers
  - implementing little evaluation metrics to compare outputs of NN

* Philippe Schwarz
  - !!!!!!!!!!!!!!Have to add once back home on own PC, don't have my notes on my laptop!!!!!!!!!!!!!!!!!!!
  - Generate NN datasets for OB and Race (trouble with cuda)
  - Trouble creating snapshots
  - Started implementing Wiki-based index


-----------
Week 7
07.06.
* Siyu Chen
  - Fine-tuning on [CosmosQA dataset](https://wilburone.github.io/cosmos/)

* Sabri Bektas
  - finetuning the NN
  - preprocessing data for one additional model CQA3
  - made changes on input shapes due new transformer model score
  - training NN with 3 transformer model inputs and new BILSTM layer
  - informing about GRU Layers

* Philippe Schwarz
  - indexed Wiki-corpus using gensim (don't do it, takes forever, especially when not being smart and creating a dictionary first, then it might have been ok)
  - Found issues with wiki model (less entries than expected and already tokenized all entires)
  - Generated new OB data for model training
  - Trouble creating snapshots (now given up, too time-consuming for no real benefit anymore)
  - Generated new NN data with the 3 models

---------
Week 8
14.06.
* Siyu Chen
  - Set up environment in [BwUniCluster](https://wiki.bwhpc.de/e/BwUniCluster_2.0_User_Access) for fine-tuning
  - Work on existing models for OpenBook dataset, RACE dataset and CosmosQA dataset to improve performance on test dataset, i.e. increase the accuracy scores on test dataset.

* Sabri Bektas
  - finetuning the NN
  - comparing lstm, bilstm and gru layers for the NN
  - preprocessing data for new input shape resulting of returning output of transformer models without last hidden layer
  - major changes on input shapes and adapting model
  - Set up environment in [BwUniCluster](https://wiki.bwhpc.de/e/BwUniCluster_2.0_User_Access) because of Memory issues and access restrictions on google colab
  - troubles fitting all data into ram, need to reconstruct and regenerate output of transformers 

* Philippe Schwarz
  - found solution to missing entries -> less than 50 words ignored
  - Implemented hidden layer for NN datasets (giant new files)
  - Generated new NN data with the 3 models
  - Looking for improvements in retriever -> realized models input is 256 tokens may length, potential huge information loss. Sentence retrieval or smaller document size needed.

---------
Week 9
21.06
* Siyu Chen
  - Set up shared workspace in Unicluster to exchange files
  - Fine-tuning on [Commonsense QA dataset](https://www.tau-nlp.org/commonsenseqa) with context or paragraph from Document Retriever part from Philippe Schwarz, since no supporting context is available for this dataset
  - Fine-tuning on OpenBook dataset with context or paragraph from Document Retriever part from Philippe Schwarz
  - Fine-tuning on all four datasets, i.e. OpenBook dataset, RACE dataset, CosmosQA dataset, and CommonsenseQA dataset with `MAX_LEN = 512` for `tokenizer`, before we just used `MAX_LEN = 256` for `tokenizer` which is not enough when using Document Retriever part

* Sabri Bektas
  - new input shape for NN therefore adapting model
  - checking inputs and recognizing critical errors in the generated data
  - manually finetuning NN ...

* Philippe Schwarz
  - Generated new OB and Commonsense data with 512 max_len (first with 1024, but later found incompatible)
  - Implemented pooling layer for NN datasets (normal file sizes again)
  - Generated new NN data with the 4 models
  - Sentence retrieval or smaller document size needed. Looking into possibilities that don't take 30 hours to complete.

----------
Week 10
28.06
* Siyu Chen
  - Use adaptive learning rate method to do fine-tuning, i.e, at the beginning larger learning rate is used to speed up convergence and during the fine-tuning smaller learning rate will be used to make sure convergence to the minimum.
  - Use adaptive learning rate method on RACE dataset, the accuracy score on test dataset has been improved from 54% to 70%, it means that the model can correctly solve about 789 questions. 
  - Use adaptive learning rate on OpenBook dataset with context or paragraph from Document Retriever part from Philippe Schwarz, but the accuracy score on validation dataset doesn’t increase as expected, the loss value on the validation dataset increases quickly which means overfitting occurs. 
  - Use adaptive learning rate on OpenBook dataset with context or paragraph from the dataset itself, but the accuracy score and the loss value on the validation dataset behavior like using OpenBook with context from Document Retriever part from Philippe Schwarz. A possible explanation might be that the size of the OpenBook dataset is too small compared with the RACE dataset. A smaller initial learning rate will be investigated to see whether it works with the adaptive learning rate method.

* Sabri Bektas
  - get to know grid search
  - implemented keras tuner to use integrated grid search
  - trained for about 16 hours over the week with keras tuner
  - increased accuracy of NN with the new hyperparameters by keras tuner

* Philippe Schwarz
  - Wanted to start separating existing wiki.txt for new elasticsearch index (Thursday), but Kernel does not start and so haystack and all current code not usable (seems Unicluster made an update?) 
  - Checked python version of the environement (same), tried to update the environement (didn't work) tried to make new environement (didn't work)
  - Contacted Support, but no response yet   
  - Since Terminal doesn't require Kernel -> downloaded wiki cirrus dump, installed older elasticsearch (6.5.4) to implement new wiki using cirrus dump (doesn't seem to work, either no response with one way, or error message with the other, possibly wrong filter settings?)

----------
Week 11
05.07
* Siyu Chen
  - Use adaptive learning rate on Cosmos dataset using context from the dataset, but the accuracy score on validation dataset doesn’t increase as expected, the loss value on the validation dataset increases quickly which means overfitting occurs. Since no labels for test dataset are available, so only check the model on validation dataset
  - Try to do adaptive learning rate on CommonsenseQA dataset, but no GPU nodes are available on Unicluster
  - Document the results of experiments on Google Colab with TPU and GPU

* Sabri Bektas:
  - hyperparameter tuning
  - Created Evaluation for at least one model answered question correct
  - implemented interface for using NN in Demo Day
  - refactoring

* Philippe Schwarz
  - Fixed Kernel issue (I didn't install the new environement properly it seems)
  - Implemented entity linker
  - Implemented DPR using Spacy entity linker
  - Investigated discrepancy between pytorch and reality -> it just makes small errors, presumably because of batching and cuda?   
  - Implemented Test-pipeline for Demo Day

------------
Week 12
12.07.
* Siyu Chen
  - Document the results of experiments on BWUnicluster and upload it to Github
  - Make some figures of our proposal architecture 
  - Prepare template slides for final presentation

* Sabri Bektas:
  - hyperparameter tuning
  - runned NN on Uni Clusters for Demo
  - Demo Day presentation
  - Demo Day video

* Philippe Schwarz
  - Ran the combined DPR/Elasticsearch trials for 100 and 200 words of DPR, no real improvement
  - Uploaded all jupyter notebooks on Git
  - Demo Day presentation
  - Demo Day jupyter notebook created   
  - Demo Day video

-------------
Week 13 
19.07
Deadline