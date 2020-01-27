# Effective Quadratures

Effective Quadratures is an open-source library for uncertainty quantification, machine learning, optimisation, numerical integration and dimension reduction – all using orthogonal polynomials. It is particularly useful for models / problems where output quantities of interest are smooth and continuous; to this extent it has found widespread applications in computational engineering models (finite elements, computational fluid dynamics, etc). It is built on the latest research within these areas and has both deterministic and randomized algorithms. Effective Quadratures is actively being developed by researchers at the University of Cambridge, Imperial College London, Stanford University, The University of Utah, The Alan Turing Institute and the University of Cagliari.

***

# Projects proposed
* Polynomial regression trees
* New quadrature routines (sampling strategies)
* Pipelining structures and task-centric speed-up
***
## Polynomial regression trees
One of the key limitations of global polynomial approximations is their inability to extrapolate well-beyond a training region, see image below.
![Polynomial fit](https://raw.githubusercontent.com/psesh/psesh.github.io/master/pictures/test.png)
One remedy to address this numerical issue is via splitting the input domain through a series of univariate partitions and then constructing polynomial approximations within each of the resulting subdomains. This requires an overarching regression tree that can make decisions on the splitting variables, the splitting points and general topology of the tree itself. 

Within Effective Quadratures, split points can be encoded by varying the lower and upper bounds for each univariate parameter, i.e.,
`horsepower = Parameter(distribution='uniform', lower=150., upper=200, order=2)`.
Once, the parameters ranges are modified, computation of the polynomial approximation (say via least squares) requires identifying the input and output data pairs that lie within the partitioned region, that will then be passed to the `Poly` class for polynomial construction. Mean squared error values can then be calculated and passed back to the parent tree. The `order` of the polynomial can also be adjusted in this manner depending on the availability of data within each partition.  

While coding up regression trees by themselves may not constitute an advance in the state-of the-art, Effective Quadratures uses orthogonal polynomials that admit some very statistically appealing properties! Having local polynomials open up the possibility of extracting moments (mean, variance) and sensitivity indices over subdomains---empowering us with greater information about a data-set or function of interest.

### Main deliverables:
- The main deliverable for this project will be the addition of a Tree parent class polytree.py that creates instances of the `Parameter` and `Poly` classes. The student should feel free to also explore the `Statistics` class; input parameter sensitivities can be used to infer decisions on splitting variables. Appropriate error messages should also be used where necessary. 
- In addition to `polytree.py`, the student will be responsible for a `test_polytree.py` file that tests the code on both univariate and multivariate data-sets. 

### Project mentors
* Pranay Seshadri
* Ashley Scillitoe
* Chun Yui Wong
***
## New quadrature routines (sampling strategies)
Delivering accurate quadrature rules---for numerical integration---remains one of the key tenets of Effective Quadratures. While there has been much research, particularly into high-dimensional numerical integration, no universal repository of such quadrature rules exists. In this project, the first universal repository of such quadrature rules will be developed.

Deliverables will be the development of a quadrature class that can return points and weights using the syntax:
`p, w = Quadrature(dimensions=10, orders=[3,2,1,2,3,1], basis=mybasis)`

### Possible mentors
* Chun Yui Wong
* Pranay Seshadri
***