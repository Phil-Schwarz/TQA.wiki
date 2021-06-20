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
  - Responsible for "Combiner" Neural Network
  - Investigating on different Neural Network architectures for Question Answering amongst them [Multiple-Choice Question Answering](https://drive.google.com/file/d/15K3lgiYLHvUb1zKf8x_F8LwY9o5pQhQ6/view)
  - Playing around with LSTM Models and sketching first look of NN structure

---------
Week 4
10.05
* Siyu Chen
  - Get the fine-tuning working on [RACE dataset](https://www.cs.cmu.edu/~glai1/data/race/) with AlbertModel using python library [transformers](https://huggingface.co/transformers/model_doc/albert.html#albertmodel) in [Google Colab](https://colab.research.google.com/notebooks/intro.ipynb#recent=true) with GPU support
  - Define the interface between Document Retriever part and Document Reader part together with Philippe Schwarz

* Sabri Bektas
  - started implementing combiner network with LSTM layer
  - looked into ZeroQA approach for implementation and model details
  - played around with RNN Models
  - generated random test data to train neural network

----------
Week 5
17.05
* Siyu Chen
  - Get the fine-tuning working in Google Colab with TPU support
  - Implement the basic pipeline for fine-tuning, checkpoints file saving, and checkpoints file loading
  - Fine-tuning on RACE dataset continuely

* Sabri Bektas
  - Trained NN with generated random test data to check input and outshapes of the model

---------
Week 6
31.05.
University holidays
* Sabri Bektas
  - implemented preprocessing of input data retrieved from coop work of Siyu and Philippe
  - training frist time of the NN with usefull data
  - getting knowledge about BILSTM layers

-----------
Week 7
07.06.
* Siyu Chen
  - Fine-tuning on [CosmosQA dataset](https://wilburone.github.io/cosmos/)

* Sabri Bektas
  - finetuning the NN
  - preprocessing data for one additional model CQA3
  - training NN with 3 transformer model inputs and new BILSTM layer
  - informing about GRU Layers

---------
Week 8
14.06.
* Siyu Chen
  - Set up environment in [BwUniCluster](https://wiki.bwhpc.de/e/BwUniCluster_2.0_User_Access) for fine-tuning
  - Work on existing models for OpenBook dataset, RACE dataset and CosmosQA dataset to improve performance on test dataset, i.e. increase the accuracy scores on test dataset.

* Sabri Bektas
  - finetuning the NN
  - preprocessing data for new input shape resulting of returning output of transformer models without last hidden layer
  - Set up environment in [BwUniCluster](https://wiki.bwhpc.de/e/BwUniCluster_2.0_User_Access) because of Memory issues and access restrictions on google colab


---------
Week 9
21.06
* Siyu Chen
  - Fine-tuning on [Commonsense QA dataset](https://www.tau-nlp.org/commonsenseqa) with context or paragraph from Document Retriever part from Philippe Schwarz, since no supporting context is available for this dataset
  - Fine-tuning on OpenBook dataset with context or paragraph from Document Retriever part from Philippe Schwarz
  - Fine-tuning on all four datasets, i.e. OpenBook dataset, RACE dataset, CosmosQA dataset, and CommonsenseQA dataset with `MAX_LEN = 512` for `tokenizer`, before we just used `MAX_LEN = 256` for `tokenizer` which is not enough when using Document Retriever part

----------
Week 10
28.06

----------
Week 11
05.07

------------
Week 12
12.07.

-------------
Week 13 
19.07
Deadline