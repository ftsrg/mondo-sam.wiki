## Benchmark Phases

Basically two groups of phases can be distinguished. The first are the composite phases and second are the atomic phases. Every composite phase behave as a container also, including another composite or atomic one, thus creating a hierarchy, a tree structure of phases. By the usage of composite phases a special and arbitrary execution workflow can be achieved. This means that different kind of operations can be executed in any order. The class diagram below represents the relationships among phases:

![Class diagram of phases](http://i.imgur.com/3SD23Vy.jpg)

In any case, an `Iterator` belongs to the concrete BenchmarkPhase instance. Note that none of the composite phases actually possess the knowledge whether they consist of atomic phases or just another composite types, but the iterators do. Their task is to provide AtomicPhase objects by returning them to `BenchmarkEngine`, where they will be evaluated.

The following sections describe the functionality of composite phases.
### Sequence Phase

A SequencePhase contains arbitrary number of `BenchmarkPhase` instances in a list and every one of them will be executed only once. A `SequencePhaseIterator` belongs to the class, which is able to iterate on the elements. For the sake of comprehension a part of the code shown below:

```java
public class SequencePhaseIterator implements Iterator<BenchmarkPhase> {

    private int index;
    private SequencePhase sequencePhase;
    private Iterator<BenchmarkPhase> iterator;

    public SequencePhaseIterator(SequencePhase phase) {
        this.sequencePhase = phase;
        this.iterator = sequencePhase.getPhases().getFirst().iterator();
    }

    @Override
    public AtomicPhase next() {
        int size = sequencePhase.getSize();
        // if returned the last AtomicPhase before
        if (index == size) {
            index = 0;
            iterator = sequencePhase.getPhases().getFirst().iterator();
        }

        AtomicPhase atomic = (AtomicPhase) iterator.next();
        if (iterator.hasNext() == false) {
            index++;
            if (index < size) {
                iterator = sequencePhase.getPhases().get(index).iterator();
            }
        }
        return atomic;
    }
```

As it is seen above, a SequenceIterator always has a reference to the SequencePhase and also contains another iterator. The latter belongs to the current phase from the list. At the end of the `next()` function an AtomicPhase will be returned to the BenchmarkEngine.The SequenceIterator is always instantiated by the SequencePhase. To represent:

```java
public class SequencePhase implements BenchmarkPhase {

    protected LinkedList<BenchmarkPhase> phases;

    public SequencePhase() {
        this.phases = new LinkedList<BenchmarkPhase>();
    }

    @Override
    public Iterator<BenchmarkPhase> iterator() {
        return new SequencePhaseIterator(this);
    }
}
```

The further BenchmarkPhase classes use the same solutions with iterators.

### Iteration Phase

Only one BenchmarkPhase belongs to the class, but that is executed more times. The threshold is defined by the `maxIteration` attribute.

### Optional Phase

The `OptionalPhase` differs from the earlier implementations in that the included BenchmarkPhase may not be executed at all. The `condition()` method defines whether an AtomicPhase will be returned or not. Note that the method is just invoked once by the iterator, which means the phase will be executed at most once. 
The `OptionalPhase` class is signed as abstract since the condition could not be determined forward, hence this is also the benchmark developer's task.

### Loop Phase

Similarly to the previous phase, a condition method defines again whether a BenchmarPhase will be executed or not. The difference this time is that, there not exists a maximum limitation of returning the certain phase to the BenchmarkEngine, since that is always happening until the condition evaluation equals with true. From rational reasons, the definition of condition is also the benchmark developer's responsibility.
