Goals (If I am not mistaken, there are two):
1. Find a "good" predictor for firm performance given a set of trails of firms
2. Verify the hypothesis that the flow of "good" employees from a "good" company to a company increases the company's value (in long run?)

Part1: Find a predictor for the firm performance (i.e. how do we know if a company is good or not)
Steps:
1. Initial "guess" based on proportion of graduates from elite universities. 
2. Run page rank using networkX lib (I still have to work on understanding page rank and how to fit our model into it).
3. Verify the ranking produced with some "authentic" resources to get a sense of how good our initial prediction is.
4. Given a measurement of the "goodness" of the rank produced, if the rank produced from the initial guess passes some threshold value, we accept the initial predictor. Otherwise, tweak the initial prediction and start over until we pass the threshold value.

Part2: Verify the hypothesis
Steps:
1. Once we have a fairly satisfying predictor to predict the "goodness" of companies, we can verify the hypothesis by running the page rank again and match it with some "authentic" resources.