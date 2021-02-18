# equadratures

**equadratures** is an open-source library for _uncertainty quantification_, _optimisation_, _numerical integration_ and _dimension reduction_–--all using orthogonal polynomials. It is particularly useful for models / problems where output quantities of interest are smooth and continuous; to this extent it has found widespread applications in computational engineering models (finite elements, computational fluid dynamics, etc). 
***

# Projects proposed
* Enhancing the user experience
* The universal quadrature repository
* Performance optimisation

***
## Enhancing the user experience

**equadratures** is seeing increasing applications across academia and industry. As part of an ongoing effort to make the code more approachable to a wider audience, this project will involve enhancing the user experience in three ways. Visualising various equadratures objects, and their underlying data, is a crucial task in many equadratures use cases. To reduce the amount of boilerplate code required for visualisations we have started developing [in-built plotting methods](https://discourse.equadratures.org/t/in-built-plotting-methods/103/3), a few examples are shown below. 

![Orthogonal polynomials](https://discourse.equadratures.org/uploads/default/original/1X/1f35c6e8adadf2de405636f138dbda5811594144.png)
![Polynomial fit](https://discourse.equadratures.org/uploads/default/original/1X/a23d6a3a4057fef2a422623ce18774ad9d75e9ea.png)

This project would involve enhancing this capability, which would include expanding the range of plotting methods and improving user customisation. Updating our [tutorials](https://equadratures.org/_documentation/tutorials.html) to show off this new user-friendly capability would also be an important part of the project. This would provide the student a fundamental understanding of some of the key building blocks within the code. Depending on the students interests, there is also the possibility of constructing an interactive set of tutorials using [streamlit](https://www.streamlit.io/), which we would embed within our [equadratures.org](https://equadratures.org/) site.


### Main deliverables
* Development of visualisation methods/functions for the main **equadratures** classes, including `Parameter`, `Basis`, `Poly`, `Subspaces` and `PolyTree`. These include (i) pie / bar charts for Sobol' indices; (ii) zonotope plots with response surfaces; (iii) polynomial response surfaces with points. 
* Integration of the new visualisation capability into the existing tutorials, and development of new tutorials where necessary (note that code for most of the tutorials is already avaliable). Additionally, for tutorials that cover some of the underlying mathematics, it would be useful to have a slides plugin.

### Stretch goals
* Development of an interactive streamlit app which will allow users to explore key functionality and use cases of **equadratures**.  

### Project mentors
* [Ashley Scillitoe](https://ascillitoe.com)
* [Bryn Ubald](https://www.linkedin.com/in/bryn-noel-ubald)
* [Pranay Seshadri](https://www.psesh.com)

***
## The universal quadrature repository
Delivering accurate quadrature rules---for numerical integration---remains one of the key tenets of **equadratures**. While there has been much research, particularly into high-dimensional numerical integration, no universal repository of such quadrature rules exists. In this project, we wish to lay the foundations for such a universal repository of numerical integration rules. The scope of this project will be limited to integration over a hypercube, e.g., line in 1D; square in 2D; cube in 3D, you get the idea.

This brings us to the main deliverables of this project:	

![Quadrature rules](https://discourse.equadratures.org/uploads/default/original/1X/13556d1dfc691a21b35101c60335a995b9e79fe7.png)

### Main deliverables:
- Validation of existing Gauss-Radau and Gauss-Lobatto quadrature rules (in `parameter.py` and their use in `poly.py`), under different distributions, and a tutorial on them. For multivariate problems understanding the degree of exactness offered when combining them through sparse and tensor product grids.
- Development of Gauss-Turan quadrature rules (with second derivatives), its testing (creating a test function `test_numerical_integration.py`) and a tutorial on it.
- Addressing _the limitation_ in the Golub-Welsch algorithm for Gaussian quadrature (see [this](https://discourse.equadratures.org/t/quadratures-parameter-and-poly/58/2)). Note that this deliverable will require a good background in numerical linear algebra and optimisation.

### Project mentors
* [Pranay Seshadri](https://www.psesh.com/)
* [Chun Yui Wong](https://ncywong.github.io/)

***
## Regularisation of polynomials

One of the central tenets of classical machine learning is the *bias-variance tradeoff*, which implies that an accurate model must 


Recent studies have shown that many machine learning algorithms, from linear regression to deep neural networks,  
Recently, the *double descent* phenomenon has seen considerable attention within the machine learning community. 

By their very nature polynomials are rather parsimonious compared to, for example, deep learning methods. This means rewriting the entire **equadratures** code in a more performance orientated programming language would yield minimal benefits. Additionally, the code is actually quite fast already since much of the *heavy lifting* involves linear algebra operations for which we can take advantage of `numpy`. However, there are certain sections of the code, such as iterative procedures and sampling methods, which could be sped up significantly if they were rewritten in a compiled language (e.g. using [cython](https://cython.org/) or [f2py](https://numpy.org/doc/stable/f2py/)). A good example is the elastic net regularised regression solver (ref [here](https://www.jstatsoft.org/article/view/v033i01)) we've recently implemented in equadratures. Our pure python/numpy version works well, however optimising its performance would allow for larger supervised ML datasets to be tackled.

### Main deliverables:
* Profile common **equadratures** tasks using [cProfile](https://docs.python.org/3/library/profile.html) or another profiling library in order to identify bottlenecks in the code. Decide on initial targets for performance optimisation.
* Rewrite targeted functions in a compiled language. We are flexible on the choice of C/C++ or Fortran based tools (e.g. cython or f2py) here, and it may come down to the student's previous experience.
* Benchmark the optimised functions to understand performance improvements for problems of different size and complexity.

### Project mentors
* [Ashley Scillitoe](https://ascillitoe.com)
* [Chun Yui Wong](https://ncywong.github.io/)
