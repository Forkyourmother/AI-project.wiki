Welcome to the AI-project wiki!

## What is the project?

#### Title

a title here for the project

#### Short description

Exploring visual attention and cross-modal compositions using pre-trained CNN for visual question answering.

#### The basics

- Starting from VQA tutorial.
- Programming in Python+Keras
- Using pre-trained CNNs such as ResNet50 or VGG in Keras.

#### The scope
- what would be the best composition strategy for cross-modal composition?
- what would be the function predicting the attention?

#### Examples of vision and language compositions

Pseudocode for three different ways to compsoe visual vector and quesition vectors, `v` for visual vectors and questions encoded as vector `q`:
```
comp1 = concatenate([v, q])
comp1 = dense(2048)(comp1)

comp2 = add([v, q])
comp2 = dense(2048)(comp2)

comp3 = multiply([v, q])
comp3 = dense(2048)(comp3)
``` 

#### Examples of attention

Considering 49 patches of image vectors, an example of attention layer and its application:
```
comp = corss_modal_compsition(v, q)
alpha = dense(49, softmax)(comp)

v_masked = alpha * v

final_composition = corss_modal_compsition2(v_masked, q)
```

#### Some related papers
* Paper about vector composition in distributional semantics:

```Mitchell, Jeff, and Mirella Lapata. "Composition in distributional models of semantics." Cognitive science 34.8 (2010): 1388-1429.```
https://onlinelibrary.wiley.com/doi/pdf/10.1111/j.1551-6709.2010.01106.x

* Paper questioning the cross-modal compsition methods:

```Collell, Guillem, and Marie-Francine Moens. "Do Neural Network Cross-Modal Mappings Really Bridge Modalities?." arXiv preprint arXiv:1805.07616 (2018).```
https://arxiv.org/pdf/1805.07616.pdf

* Paper application of attention models on image captioning (without details of attention layer):

```Xu, Kelvin, et al. "Show, attend and tell: Neural image caption generation with visual attention." International conference on machine learning. 2015.```
https://arxiv.org/pdf/1502.03044.pdf

## How to implement?

- Try different functions for attention
- Try different funcitons for vector compositions

## How to do the project? (Practicals)

Writing a short report / log in wiki.