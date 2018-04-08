If you're new to Azure Logic Apps then here's a pretty good place to start. We'll start with the basic concepts of Logic Apps and some samples to get you started. So here we go...

# Triggers
So what you're building is what's called a workflow. Some event must occur to start the workflow, that's called a trigger. There are numerous triggers to select from, for example, you can watch a storage account for new files(blobs) being added, or listen to a Service Bus (this is a good way for chaining multiple Logic Apps together). A very popular one is the HTTP request trigger. This will provide your Logic App with a URL endpoint which means external systems could then kick off your workflow.

# Actions
All other 'do something' steps in your workflow are called actions. Here you can do many things like post to your Twitter account, write to storage or call an API to another system. 

# Conditionals
This is simply put an 'If/Else' statement. If you've ever said to a kid something like "If you eat your dinner you can have desert, else no desert" then you're well versed in "If/Else" statements. The concept is the same here. Two paths will be created and based on the set condition your workflow will follow one of them. A recent upgrade to Logic Apps has allowed for much more complex conditions, but the idea is still the same.

# Flow Control
Outside of conditionals there are a couple of other options for controlling the flow of your workflow.
* For Each - If your work flow contains a collection of items you can use a For Each to perform work on each item of that collection.
* Switch Case - This can be seen as an 'If/Else' statement on steroids. Instead of just two paths you can set up multiple paths based on the value of one condition, so instead of "If you pass the test we can go out for dinner, else you won't get any dinner at all" you can create more complex scenarios like "If you get an A on the test we'll go to a Steakhouse, but if you get a B we'll go to a middle of the road restaurant, but if you get a C we'll stop for fast food, and anything else means no dinner" (I know my examples are food based... I have a problem).
* Do Until - This statement is if For Each and If/Else had a baby. The steps that reside within your Do Until block will continue to be executed until the condition of the block returns null... If you use 'TRUE' as your condition in this you will end up owing Microsoft a TON of money :).

# Costs
Speaking of, Cloud Platform pricing can get very confusing, so read as much as you can and ask questions. Most Logic Apps will benefit running as a consumption plan, meaning that you pay only when the app is run, but the cost still depends on the app itself. Check out the [Azure Price Calculator here](https://azure.microsoft.com/en-us/pricing/calculator/). Click on 'Integration' and you'll see Logic Apps there. Cost will depend on the number and type of actions within your app. This is where loops and traffic can get you int trouble. Also, there is no possible way that I might have built a Logic App that would have cost $8k a month.