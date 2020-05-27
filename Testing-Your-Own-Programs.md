## Step One: Problem Construction

In order to test your own program, it must first be appropriately formatted. In the context of the TilingSolver, that means that each program must be encoded as a set of Edge objects, along with a list of variable size lists.

Here we have a basic example of how to specify the inputs required for the construction of a Problem object.

def make_basic_edge_set():
    edge_set = {Add(0, 'f', ['a', 'b']),
                Add(1, 'f', ['f', 'a']),
                Mul(2, 'g', ['b', 'c']),
                Add(3, 'h', ['e', 'g']),
                Mul(4, 'i', ['d', 'c'])}
    # [l_l, l_s, s_l, s_s]
    vertex_sizes = [['d'], ['c'], ['a', 'b'], ['e']]
    return edge_set, vertex_sizes

Ass you can see, the set of Edge objects is constructed using the existing implemented operations. So for encoding the operation "f = a + b", you must construct an Add object, supplying the global program index (you can just use the line number of your program) as the first argument, followed by the output variable name, and a list with the inputs to the operation. The length of these inputs will vary depending on the operation. For example, the transpose operation only has one element in the input list (but it must still be represented as a list, not as a single string). Currently, each expression is constrained to only output one object, so output tuples, although standard Python, are not supported.

Once the edge set has been constructed, the sizes of all input variables must be specified. This is accomplished with the vertex_sizes list. It is a list of lists, with one list each for the MatrixSize.large_large, MatrixSize.large_small, MatrixSize.small_large, and MatrixSize.small_small sizes.

With these two constructed, you can pass the two as parameters to the Problem constructor, as seen in the setUp function for the TestProblem unittest class.

def setUp(self):
    edge_set, vertex_sizes = make_basic_edge_set()
    self.problem = Problem(edge_set, vertex_sizes)

That's it! You have successfully constructed a Problem object

### Step 1.1 Random Program Generation

Using the random program generation code is fairly simple. There are three optional arguments, the seed, the number of expressions (lines) desired, and the number of initial variables. The seed is for ensuring the problem can be regenerated if desired. The number of expressions, and initial variables are supplied in case a certain program length or width (number of independent expressions that can be executed simultaneously) is desired.

Let's look at an example. First we generate the problem, and the list of inputs to the problem. The latter could eventually be generated from the dependencies implicit in the problem, but that functionality has not yet been implemented. This is simple, with the generate_random_problem method from util_test.

problem, inputs = generate_random_problem(seed, num_expressions=num_expressions, num_input_vars=num_input_vars)

If we want to print the program, we can run generate_entire_program, which will insert both matrix creation statements, and the rest of the program.

print(generate_entire_program(inputs, problem))

## Step 2: Testing using Solve methods

With a problem object constructed to represent the problem, we can then move into testing the performance, and optimality of generated tilings, of the GreedySolve algorithm.

The GreedySolve algorithm requires four parameters which shape its execution. These parameters are tau, tau_prime, b, and eta. Tau is a threshold on the number of all possibilities, such that any program with an exhaustive search space smaller than Tau is permitted to search for a global minimum cost.
Tau_prime is a similar threshold, but this time on the number of possibilities for the selection of algorithmic implementations of the operations in the program.
B is a parameter for specifying the bucket size in the compute_greedy_order() method. Eta is a weight measure for determining admittance to the bucket in compute_greedy_order.

So, in our experiments so far, a problem with 80k possibilities takes 4 seconds on a reasonably good machine (with single-threaded Numpy). Depending on how long you are willing to wait on the exhaustive search then, you may choose tau accordingly.

Specification of tau_prime is a little more difficult. This difficulty arises from the fact that multiple exhaustive searches will be carried out for every representative of the implementation search space. While tau is a straight-forward measure of the total number of iterations of the algorithm, tau_prime represents some number of groups of smaller exhaustive searches.

We have not run a sufficient number of tests varying b yet to assign even an anecdotal best-practice recommendation. The situation is similar with eta.

However, once the parameters are decided, one need only call the solve function with arguments as (Problem, tau, tau_prime, b, eta). The last four are keyword arguments, and have defaults of 10, 20, 2, and 0.1 respectively. A call to solve then will look like this:

result = solve(problem, tau=80000, tau_prime=100, b=4, eta=0.05)

And that call will return a list of tuples of the cost, and solution for each weakly-connected component in the partial order graph of the program.

So the program:

f = a+b
f = f+a
g = b*c
h = e+g
i = d*c

generates the following output (with only one connected component)

{'add3': (2.0, {'g': 'row', 'h': 'row', 'e': 'row', 'c': 'col', 'b': 'row', 'mul2': 'dot_d', 'add3': 'normal'}), 'mul4': (0.9, {'c': 'block', 'i': 'block', 'd': 'block', 'mul4': 'cannon'}), 'add1': (2.0, {'b': 'row', 'f': 'row', 'a': 'row', 'add0': 'normal', 'add1': 'normal'})}

        



