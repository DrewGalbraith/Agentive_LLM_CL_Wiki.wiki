This project will involve either training an LLM from scratch or finetuning an existing model. Each consideration is discussed below.

**1. To finetune would require an accessible LLM (probably GPT2-small).** This approach is not entirely true to our mission. Models don't ever truly forget what they've learned. Instead of having a model learn through human traits as opposed to the traditional manner of training, this approach utilizes both. It could offer good insights on the validity of a hybrid approach later down the road.

**2. To train up we would use a language head alongside pretrained word embeddings,** to jumpstart the process but give us the customizability we hope for with the model's learing experience.

We ultimately decided to go with **the first** option, as it is much more accessible at this stage. We may move to the second approach soon after evauluating the first.


## A Tentative Design / Todo List

1. Setup GPT2-small for finetuning
2. Function to Grab random doc from wiki pages (Function S)
3. Funtion to prep file for GPT-2 submission
4. Train on 1/x portion of doc
5. Function to eval perplexity.
6. Eval continuance (Function F)
7. function to jump back to either 4 & 5 or 2 (Function S)
8. Function to log visited files, perplexity levels 





## Q&A:
- How much text of any given article/wiki page/tweet do we decide to read in before reevaluating interest?
- 