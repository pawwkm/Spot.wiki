# What is Spot?
When designing a programming language that is meant to be implemented by hand afterwards, there is not really any tools to rely on, which is error prone. Spot is an effort to remove many common errors by analyzing a syntax. Furthermore Spot has domain specific language (dsl) for testing a syntax in various ways, much in the same way unit testing is done.

To make sure that you have implemented the parser correctly you use the fuzzer to generate all the valid input for a given syntax (within user defined constraints) then feed it to you parser.