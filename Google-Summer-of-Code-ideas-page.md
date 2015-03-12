## Python and OpenML
Python is one of the leading languages to develop machine learning systems, and contains many mature modules such as scikit-learn. What is still missing is the possibility for these systems to share their datasets, workflows and experiments in a structured way so that others can build on them. 

OpenML.org is a service that allows people to:
* share and organized machine learning datasets, so you can filter through 1000s of datasets based on certain properties
* create tasks (such as classification, regression, clustering) on these datasets that are machine interpretable and executed in an automated fashion (e.g. in Python programs)
* share and download programs that solve these tasks and generate the required output (e.g. models and predictions)
* share and download the results of experiments, so you can immediately compare your models to the state of the art and build on the work of others (e.g. for meta-analysis)

You can watch a talk on OpenML here: https://www.youtube.com/watch?v=J84Eg-0RlCk

OpenML is also completely open source, has an extensive REST API, and can readily interface with machine learning libraries in Java and R, but Python support is still largely missing today.

There are machine learning dataset repositories for which Python connections exist, such as mldata, but OpenML is meant as a full collaboration platform where scientists can also share code and empirical results, and build better machine learning systems collaboratively.

## GSOC ideas
Bridging Python and OpenML would be very useful for all Python programmers interested in machine learning. The projects consists of one main goal, and several smaller goals which build upon it. Here are some ideas to reach this goal and that can be executed in the context of the Google Summer of Code (GSOC):
* Main goal: Build a module that interfaces Python programs with the OpenML web API. This will allow scientists to download and share machine learning datasets, tasks, programs and experiments. A prototype implementation exists, but GSOC participants can take this much further and develop a powerful interface between the OpenML and Python communities.
* Building on this:
    * A popular way to share machine learning studies are IPython Notebooks. It would be great if these can be incorporated into OpenML so that machine learning people can import data sets directly from OpenML into notebooks and thus quickly do many machine learning studies. This would be a major step forward for massive scale reproducible machine learning research.
    * Connect OpenML closely to scikit-learn, so that new powerful functions can be offered to do large-scale machine learning experiments. For instance, scikit-learn algorithms could automatically be run on 1000s of OpenML datasets and the results could be immediately uploaded and organized online, where they can be compared to the state of the art, including algorithms from other platforms such as R, WEKA, MOA,... An integration with mlr (the most extensive R package for machine learning) already exists and a video can be watched here:
https://www.youtube.com/watch?v=rzjkT1uLNi4

## Resources
* OpenML on GitHub: https://github.com/openml
* OpenML website and API documentation: http://www.openml.org
* OpenML-Python interface (with very little functionality): https://github.com/openml/python
* OpenML-Python interface documentation: https://readthedocs.org/projects/openml/

## Mentoring
Possible mentors:
* Matthias Feurer, Freiburg University
* Andreas Mueller, NYU Center for Data Science
* Joaquin Vanschoren, TU Eindhoven
* ...

## Skills required

* Practical machine learning experience in python, e.g. by using a package like scikit-learn or pylearn2
* Python programming (2 and 3)
* Basic git/github skills

## Test

There are two possibilities:

* Extend the documentation section [working with tasks](http://openml.readthedocs.org/en/latest/#working-with-tasks). It should include a walkthrough on how to:
    * download a task together with a dataset
    * load train/test splits from OpenML 
    * evaluate a random forest from scikit-learn on that task
* Implement one of the following [missing API](http://openml.readthedocs.org/en/latest/progress.html) calls:
    * authenticate.check: Prior to sending a REST call to the OpenML server, the python program should check whether the user is still authenticated. If not, it should re-authenticate the user.
    * run.get: This call should download all information about a run and store it in a python object.

