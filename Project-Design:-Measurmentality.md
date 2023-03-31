The obvious advantage of traditionally-trained LLMs (TLLMs) is that they become wonderful generalists. So if it's not broke, why are we fixing it? Well, versatility is not the only metric of utility. We would like to make a more 'human' model, a model that learns more like us to see if it can *respond* more like us. So how can we measure that?

The short answer is, we're not sure.

Thus, we'll measure it against a TLLM in all senses:
- Quality of generation (could this be something a human said?)
- Perplexity measures
- Training time
- Loss metrics

### Text Quality

This is the only strictly linguistic evaluation of the data, and perhaps the most helpful for diagnosing architecture weaknesses.
At its most basic level, a generation has to be syntactically correct. Then, we expect semantic coherence, and last, we evaluate the pragmatics of the generation (i.e., does the response seem appropriate given the prompt?).


### Logistic Measurements

Two baseline comparisons make sense: measuring against a model finetuned on all the same content as the agentive one chooses, and one TLLM.

### Q&A:
- What are we optimizing for?
- How will we measure this, exactly?
