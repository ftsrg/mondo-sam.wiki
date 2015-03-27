The MONDO-SAM implementation provides a common framework in Java for benchmark developers. The main goal is to define an interface for the most commonly used components of the area of benchmarking. Besides an abstract layer MONDO-SAM also possesses ready-made implementations such as:

1. An **Engine** for the main execution of benchmark phases
2. Automatic and easily extensible result serializer
3. Built-in reusable metric classes
4. Arbitrary structure support for benchmark phases
5. Automatic visualization of the benchmark results in **R**

On the other side, the benchmark developer has to define the behavior of the main components, which are the following:

1. A **Scenario** which contains an arbitrary hierarchy of phases
2. **Phases** with operations which symbolize the atomic execution units
3. **DataToken**, a communication unit between phases
4. **Case** which specify a particular behavior of phases

Currently MONDO-SAM does not provide an interface for benchmark case definitions, but require for them existence especially under the process of result serializing and reporting.