Welcome to the Horse wiki!

Horse is a data driven scripting language designed to make analyzing data quick and simple. Horse strives to make common analytical tasks quick and painless. Below are Horse's design goals, some of which are still a work in progress:
* Make common analytical tasks simple to code and execute.
* Handle medium size data sets efficiently.
* Make data conversions quick and painless.
* Provide tools for deeper analysis, like running regression models or training neural networks.
* Assist with common data problems like scrubbing, merging, and ingress/egress. 

With these goals in mind, it is important to understand what Horse is not designed to do:
* Live with Hadoop: Horse is not designed for extremely large data sets and it currently can't run on multiple machines. For large scale analytics, consider something like Hadoop or MySQL.
* Be secure: Horse was NOT designed with data security in mind. Sensitive information like social security numbers or credit care information should not be kept in Horse data sets.
* Be pretty: while this will change in the future, currently Horse just crunches numbers and doesn't have support for visualization or report generation.

