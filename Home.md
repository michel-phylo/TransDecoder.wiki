# Welcome to the TransDecoder wiki! (ADERA3)

## **Building a Text Mining Deep Learning Neural Network**

We used a question–answer pipeline consisting of two phases. The first phase aims to text mine relevant publications to extract compounds that could activate Nrf2. The sentence embedding was calculated for each publication using a DAN auto encode, together with the imposed question. All putative answers were ranked using an optimized sorter function, and the highest answer presented. The second phase aimed at filtering the answers according to their relevance using a DCN neural network.




## **4.3. The First Phase Used a DAN Neural Network Approach**

For the DAN neural network testing, the database was built in the JSON format using publicly available literature. We downloaded 100 files in PDF format from PubMed with the query term “chronic diseases”, “drugs”, and “oxidative stress”. Text was then extracted from each of these files utilizing Tika python library (v 1.19) using the “parser.from_file” function to parse each file [76]. After that, the natural language processing (NLP) python module was employed to perform sentence tokenization into unique sentences with the tokenizer “nltk.data.load english.pickle” [77,78]. All tokenized sentences were then written into the database using json.dumps function in JSON module [79,80]. We employed the Google universal encoder to calculate sentence embedding in Tensorflow. Google universal encoder uses a deep averaging network (DAN) [81] as its composition function. The primary advantage of the DAN encoder is that compute time is linear to the length of the input sequence [6,19]. By this approach, input embedding for words and bi-grams are first averaged together and then passed through a feedforward deep neural network to calculate sentence embedding [18]. Overall, the encoder takes as input a lowercased Penn Treebank (PTB) tokenized string and outputs a 512-dimensional vector as the sentence embedding. The code was run in the Jupyter notebook on Google Colab [82,83]. We benchmarked several functions to identify the most accurate correlation technique. We analyzed the answers generated for ten manually benchmarked questions using the built database. The correlation between the questions embedding and each sentence embedding was calculated using two different approaches: (i) inner product and (ii) Gromov–Hausdorff. The results were then sorted and the highest answer was assumed to be the most relevant. Then, for each of the ten questions, the values of true positive, true negative, false positive, and false negative were calculated. The true positive is defined as the ability of the workflow to locate a sentence in the document that contains the name of a compound. Finally, we computed the f-score to evaluate our different correlation approaches.

## **4.4. The Second Phase Used a Differential Convolution Network (DCN)**
## ****
To ensure the relevance of the putative compounds identified by the previous phase, we added a deep network that consists of two convolution networks, where the features of the embedding of the question sentence is extracted using a single convolution network. Similarly, the embedding of each sentence is fed into another convolution network. Then the similarity between the features is computed using the least mean square method. For training and testing this network, we used an in-house QA answer JSON dataset.


## here is an example of the workflow and the results
![](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7249014/figure/molecules-25-02155-f002/?report=objectonly)

to read the original article, please visit
[Article](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7249014/ )
