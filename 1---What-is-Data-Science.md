# 1 - What is Data Science

## Living in a Data Science World
Have you ever had a shopping website suggest a product to you? What about a credit card put on hold because of fraud detection? How many times a day do you do a Google search?

![Living in a Data Science World](https://github.com/DougH-code/GeneralAssembly/blob/master/general_assembly/1-1_data-science-world.png?raw=true)

There’s no need to welcome you to the world of data science — you’re already living in it!

In this unit, we will demystify this expansive field.

## Learning Objectives
By the end of this lesson, you'll be able to:

* Define the field of data science.
* Identify examples of data science in various industries and use cases.
* Survey components of the data science field and discuss whether they are stable or developing.

## What Is Data Science?
In general, data science is defined as the practice of extracting insights from data to guide decision-making. To achieve this, data scientists leverage a combination of computer skills, statistical understanding, and subject matter expertise.
Put plainly, it’s the application of scientific techniques to data to solve problems.

![1-2_data-science-comic.png](https://github.com/DougH-code/GeneralAssembly/blob/master/general_assembly/1-2_data-science-comic.png?raw=true)

## Now Hiring: "Data Something-Ist"
Data scientists are not always referred to by the same title. In fact, there are dozens out there. Here are a few common roles that may use data science techniques:

* Data scientist.
* Data analyst.
* Business intelligence analyst.
* Data visualization expert.
* Researcher.
* Engineer.
* Statistician.
* Developer.

## So, What Do Data Scientists Actually Do?
First off, it’s important to understand the skills involved. Data scientists commonly combine:

* Business intelligence.
* Machine learning modeling.
* Database design/big data.
* Applied math and statistics.
* Programming.
* Study design.

## Who Does What?
Different data science roles require different skill sets. For instance, skills used by researchers aren’t the same as those used by developers.

The skills that General Assembly Immersive students learn align most closely with those used by data scientists on the job. Students gain knowledge to apply to a wide range of roles and projects, focusing on the foundations of stats, programming, and machine learning.

![1-3_ds-alternate-graphic-3](https://github.com/DougH-code/GeneralAssembly/blob/master/general_assembly/1-3_ds-alternate-graphic-3.png?raw=true)

## How Do Data Scientists Solve Problems?
Most data scientists apply a version of the scientific method to analyze an issue. At General Assembly, we call this the Data Science Workflow, and we’ve broken it down into a series of steps.

1. Frame: Develop a hypothesis-driven approach to your analysis.
1. Prepare: Select, import, explore, and clean your data.
1. Analyze: Structure, visualize, and complete your analysis.
1. Interpret: Create recommendations and business decisions from your data.
1. Communicate: Present insights from your data to different audiences.

![1-4_Revised-Data-Framework-White-BG.png](https://github.com/DougH-code/GeneralAssembly/blob/master/general_assembly/1-4_Revised-Data-Framework-White-BG.png?raw=true)

## Reliable and Reproducible
Our problem-solving framework helps produce results that are reliable (so findings are more accurate) and reproducible (so that others can follow the same steps and achieve the same results).

Note that, depending on the problem you’re trying to solve, the Data Science Workflow will not always be linear. You may have to repeat some steps before drawing any conclusions!

We’ll explore these steps through an example project in the following slides.

## How About an Example?
Here’s a scenario:

Global shipping company Planet Express has hired you to determine how likely users of the service are to become repeat customers. In your data arsenal, you have the following:

Customer demographic data from 2013 to 2017 (profession, company size, location).
Previous delivery data for these same customers (days since last delivery, total number of deliveries).

![1-5_shipping-company-logo](https://github.com/phvrside/GeneralAssembly/blob/master/general_assembly/1-5_shipping-company-logo.png)

## Step 1: Framing Our Problem
In Step 1, we frame our problem. Our goal is to develop a clear hypothesis for our analysis.

We might begin by asking questions like:

* Are previous Planet Express customers likely to request a repeat delivery?
* What factors are likely to influence a customer’s decision to reuse Planet Express for delivery?

![1-6_frame](https://github.com/phvrside/GeneralAssembly/blob/master/general_assembly/1-6_frame.png)

## Step 2: Preparing Our Data
In Step 2, we prepare our data. To start, we’ll want to select and import the data we intend to use. We might do this by asking a series of questions:

* What data are provided, if any?
* Does this data describe the problems we’re trying to solve?
* Are there enough data points to adequately explore the issue?
* Is this data set trustworthy? How was it collected?
* Do we need to go out and collect more data?
* If so, where should we collect additional data?
Solving problems with data may require you to work with a number of different data sources. These include:

* Structured and unstructured data from the web (e.g., Google Analytics, HTML).
* Data from files (e.g., CSV, XML, TXT, JSON).
* Data from pre-existing databases (e.g., SQL, NoSQL, AWS).

[IMAGE 1-7]

Step 2: Preparing Our Data (Cont.)
To complete Step 2 and finish preparing our Planet Express data, we’ll have to:

* Select relevant data.
* Import this data.
* Explore and verify our data.
* Clean our data, when necessary (Hint: It’s always necessary).

We have the following Planet Express data:

* Demographic information (profession, company size, location).
* Previous delivery data (days since last delivery, total number of deliveries).
So, what do we need to do next?

## Step 2: Preparing Our Data (Cont.)
If you guessed, “Figure out a way to load our data and take a look at it,” you’d be right! There are many ways to do this in Python (a back-end programming language). Let’s skip to the next step and begin exploring our data.

Our goal is to verify the quality of the data set we’ve been given so that we can figure out if we can use it to answer our questions. We might begin by exploring any source documentation provided with our data. Let’s assume we’ve been given a data dictionary that describes the content and types of data in our tables.

Here’s an example that lists the variable, description, and type of variables we’ve been given:

| Variable | Description | Type of Variable |
| --- | --- | --- |
| Profession | Title of the account owner | Categorical |
| Company Size | 1: Small; 2: Medium; 3: Large | Categorical |
| Location | Planet of the Company | Categorical |
| Days Since Last Delivery | Integer | Continuous |
| Number of Deliveries | Integer | Continuous |

## Step 2: Preparing Our Data (Cont.)
OK, so we’ve got some great data, we’ve validated the set, and we’re ready to dive in.

Wait, is that a missing field? And why are some of these numbers incorrectly labeled?

Looks like we have some cleaning to do.

Whether you’ve collected your own data or are working with data prepared by others, you’ll almost always need to devote some energy to cleaning.

## Step 2: Preparing Our Data (Cont.)
Data scientists frequently joke that they spend about 80 percent of their time cleaning data and only 20 percent actually creating predictive models. In other words, data cleaning is a fact of life.

Data cleaning methods include, but are not exclusive to:

* Format column values.
* Differentiate between qualitative and quantitative data.
* Remove unnecessary features.
* Integrate multiple data sources.
* Address missing values.
* Choose a data sampling methodology.
* Sample your data.
* Create columns derived from our data (e.g., feature engineering).

## Step 3: Analyzing Our Data
Let’s assume we’ve finished up and our data set is now squeaky clean. Bravo! Time to move on.

For Step 3, we’ll analyze our data. We might do things like:

* Structure, segment, or isolate parts of our data.
* Visualize our data using various methods.
* Calculate and compare our selections.

Depending on the problem we’re trying to solve (and the type of data we’re working with), our analysis could take many different forms. When in doubt, think back to your original goals in Step 1: What is your hypothesis? What are you trying to prove or measure from this data?

To do this, you might start by calculating some basic statistics or visualizing relationships between specific variables.

[IMAGE 1-8]

## Step 4: Interpreting Our Data
Once we’ve visualized and analyzed our data, we’ll be able to interpret it. But, what does that mean?

In Step 4, we’ll use our analysis to answer our hypothesis and then use this answer to make predictions about future data. This allows us to create meaningful, real-world recommendations.

How does this work? We might:

1. Recall our Planet Express hypothesis.
1. Review our prior visualizations and calculations.
1. Create a model that demonstrates how our analysis answers our original hypothesis.
1. Test this model on a sample set of new data to see if it continues to hold true.
1. Refine our model until we’re confident that we can make recommendations from it.

Our hypothesis from Step 1 should guide our approach and analysis in Steps 2 and 3. In Step 4, our goal is to create a general model that interprets our data and resolves our hypothesis. Once we’ve tested this model on new data, we’ll be able to use it to make predictions and justify future decisions.

[IMAGE 1-9]

## Step 4: Interpreting Our Data (Cont.)
You may be thinking, “Is it really that simple?”

Yes and no. We’ve simplified this process a bit; selecting and building models is both an art and a science. For one thing, there are many different types of models and approaches to choose from.

However, most data practitioners don’t memorize all of them — they merely learn to associate certain kinds of problems with certain kinds of models. When they encounter new problems, they do what any of us do: [They look them up!](https://datascience.stackexchange.com)!

General Assembly’s data science training helps students learn about a variety of methods that can be used to solve more than 70 percent of data problems people encounter in the field, including regression, classification, k-nearest neighbors, clustering, decision trees and random forests, and more!

## Step 5: Communicating Our Findings
Once you’ve successfully built a model that can interpret your data and help justify real-world recommendations, what next?

You tell someone!

In Step 5, it’s time to **communicate** our results and recommendations to an audience of stakeholders. Who needs to be informed? Who needs to be persuaded? Who needs to be told what to do?

In our Planet Express example, this might mean informing the board about our findings and suggesting that our team take immediate action to resolve future issues.

[IMAGE 1-10]

## Step 5: Communicating Our Findings (Cont.)
No matter how brilliant your model is or how illuminating your findings are, they won’t matter if no one listens. You’ll need to help your audience understand your process, care about your results, and persuade them to take any next steps.

In other words, presenting solutions with data involves many of the same considerations as any other field. You’ll want to do things like:

* Consider your audience.
* Create powerful visuals.
* Tell a meaningful story.
* Practice your presentation beforehand.
* Be prepared to answer questions.

Your goal in Step 5 is to share your information and inspire action!

## Step 5: Communicating Our Findings (Cont.)
How do you do this, exactly? What does a compelling data-driven presentation look like?

A few key components to consider, include:

* Summarizing your findings.
* Labeling all plots and visualizations.
* Restating your hypothesis and initial assumptions.
* Describing your data and process.
* Explaining your model’s strengths and limitations.
* Providing an appropriate degree of disclosure for your audience (especially when dealing with proprietary data or sensitive user information).

## Off We Go!
There you have it — General Assembly’s Data Science Workflow at a high level. This problem-solving framework will serve as your guide throughout our programs (and your career).

[IMAGE 1-4]