Welcome to the Tick-T-Test-AAD-UDF wiki!
#https://github.com/nsalhab/Tick-T-Test-AAD-UDF

# What is this about?
This is the code of a custom anomaly detection algorithm using
Welch's t-test for the null hypothesis H0.
It consists of two-sample location test, used to validate the hypothesis that the related two populations have equal means.


The T-Test code is implemented in Python and uses the scipy stats library.

## Environment:
Kapacitor is designed to integrate easily with any algorithm that fits specific domains.
In Kapacitor's jargon, these custom algorithms are called User Defined Functions (UDFs).

# How does the algorithm work?
To keep our anomaly detection algorithm simple, let’s compute a p-value for each window of data we receive, and then emit a single data point with that p-value. 
To compute the p-value, we use Welch’s t-test. 
For a null hypothesis, we will state that a new window is from the same population as the historical windows. 
If the p-value drops low enough, we can reject the null hypothesis and conclude that the window must be from something different than the historical data population, or an anomaly. 

## What about the operation of the UDF?

Kapacitor will spawn a process called an agent. 
The agent is responsible for describing what options it has, and then initializing itself with a set of options. 
As data is received by the UDF, the agent performs its computation and then returns the resulting data to Kapacitor. 
All of this communication occurs over STDIN and STDOUT using protocol buffers. 
As of this writing, Kapacitor has agents implemented in Go and Python that take care of the communication details and expose an interface for doing the actual work. 
For this algorithm, we will be using the Python agent.


# How does the algorithm work in details?
![](https://github.com/nsalhab/Tick-T-Test-AAD-UDF/blob/master/images/t-welch.png)

// We define a constant alpha to denote the desired significance level.
var alpha = 0.001
The p-value is defined as the probability, under the null hypothesis H0 as opposed to Ha denoting the alternative hypothesis) about the unknown distribution F of the random variable X, for the variate to be observed as a value equal to or more extreme than the value observed.


The smaller the p-value, the higher the significance. This is because, p-value tells the investigator that the hypothesis under consideration may not adequately explain the observation. 
The null hypothesis H is rejected if any of these probabilities is less than or equal to a small, 
fixed but arbitrarily pre-defined threshold value α, which is referred to as the level of significance. 
Unlike the p-value, the α level is not derived from any observational data and does not depend on the underlying hypothesis;

The statement being tested in a test of statistical significance is called the null hypothesis.
The null hypothesis is a statement of 'no effect' or 'no difference'. It is often symbolized as H0. 
The procedure for deciding goes like this: 
Take a random sample from the population. 
If the sample data are consistent with the null hypothesis, 
then do not reject the null hypothesis; 
if the sample data are inconsistent with the null hypothesis, 
then reject the null hypothesis and conclude that the alternative hypothesis is true.

H0: μ1 = μ2 or H0: (μ1 - μ2 = 0)

where

H0 = the null hypothesis,
μ1 = the mean of population 1, and
μ2 = the mean of population 2.


# Installation
## Prerequisites

1- We assume that you have already installed the TICK stack from its [influxdata](influxdata.com/).
If not,
a quick way to get you started is to install it in a sandbox as elaborated [influxdata-sandbox](https://github.com/influxdata/sandbox).
2- The script requires python to be installed in your system, too.

## How to integrate this module?
In order to configure Kapacitor for our UDF, we need to add this snippet in the file called 
kapacitor.conf
to your Kapacitor configuration file (typically located at /etc/kapacitor/kapacitor.conf).In the configuration we called the function tTest. That is also how we will reference it in the TICKscript.

Notice that our Python script imported the Agent object, and we set the PYTHONPATH in the configuration. 
Clone the Kapacitor source into the tmp dir so we can point the PYTHONPATH at the necessary python code. 
This is typically overkill since it’s just two Python files, but it makes it easy to follow.