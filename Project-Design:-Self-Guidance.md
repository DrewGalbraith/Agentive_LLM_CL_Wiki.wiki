# Generally speaking...
This task can be broken down into two fundamental questions:
1.  When do we change topics? (Function '_**F**_ ') 
2. What do we change to? (Function '_**S**_ ')

Ideally, this will break down to something of a formula, like in the attached picture.

![338674573_1259527547994632_822173196672040804_n](https://user-images.githubusercontent.com/95897287/229251914-ff1b29f2-679c-4c92-8561-a58fb5b8837b.jpg)


*Note, func __**S**__  will start as random selection, either to be picked up or dropped by func __**F**__.


## ZPD and attention span (Func  _**F**_ )
How long will humans spend with a text, given its percieved difficulty/their familiarity with it?
This piece of function _F_ will be one of the main driving factors of the model's agency. It helps answer when we switch by assessing [perplexity](https://huggingface.co/docs/transformers/perplexity). It takes the absolute difference between some ideal perplexity __p*__ and the actual perlexity measurement, where the closer that value is to 0, the more likely it is we'll continue reading from that document. If the actual measured perplexity is very high, then the document is understood to be too difficult. If it is very low, then we expect to know it well enough that it doesn't interest us. In either case, a high absolute difference is generated and we're more likely to stop. 

## Cognitive Dissonance (Func _**F**_ )
Model's willingness to accept contradictory information/ rewrite old information.
This part of func _**F**_  can be thought of as some α(gradients) where 1. we find all gradients from timestep+1 that exceed a threshhold, and 2. of those, which are moving directly opposite to direction at the current timestep? Those could indicate direct opposing belief sets. Also, consider using an entailment model that takes in a sentence start and the model's prediction of and actual end of the end of that sentence. Compare the prediciton to the ground truth and get a measure (classification?) of agreement; thus, contradiciton can be identified. This will require opening another can of worms though, i.e. training up another model.

## Curiosity (Func _**S**_ )
This piece of function _**S**_  will might help us know what to search next as we find items of disproportionately high perplexity in relation to the text average. We might imagine a stack of max size _n_ where we add new search topics. If we finish with topic as defined by function _F_, then we pop it from the stack and continue training on the preceding data. If we pass _n_, the bottom of the stack drops out. We could alternatively just let the _F_ decide what to prune as it continues back down the stack of no defined capacity, or a combination of the two. 


## Information Salience (search engine- what does the field call this?) 
What information do humans intake and retain? Beginning and end of discourse? Titles and headers? Can maybe be implemented in search engine, as opposed to the model.


## Memory
Given exposure to 100% of the text, what percentage do humans retain, and which pieces? 

... we don't really want to touch this atm.


### Q&A:
- Is the first fundamental question just a reinvention of curriculum learning?
- Is the second fundamental question just a reinvention of recommender systems?
These don't inalidate our study, it may just provide us resources to turn to. Specificaly, look into SPCL.
- Do CL methods use *all* the training data, or do some draw from large coproa and just continue until they've reached an acceptable minima?
