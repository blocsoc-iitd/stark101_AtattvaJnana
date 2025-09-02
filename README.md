# Atattva_Jnana ZK Workshop (Based on STARK101)

## About

This repository is adapted from [STARK101](https://starkware.co/stark-101/), originally created by the StarkWare team, and used as the foundation for our Atattva_Jnana Zero-Knowledge (ZK) workshop. The tutorial and code have been modified with additional technical details and examples to suit our workshop’s learning objectives.

**Note:** The original STARK101 content is credited to StarkWare. This fork introduces new explanations, exercises, and technicalities relevant to our workshop.

## Recorded Lectures

Watch the recorded lectures for this workshop on YouTube: [Atattva_Jnana ZK Workshop Lectures](https://youtube.com/playlist?list=PLQpVqrgJuYd3NXvCWR6lvl8KOqCH2MSvt&si=0QrcEcAi6Ecs3wNM)

## What are zk-STARKs?

zk-STARKs (**Zero-Knowledge Scalable Transparent ARguments of Knowledge**) are cryptographic proofs that allow one party (the prover) to convince another party (the verifier) that a computation was performed correctly, without revealing any details about the computation itself. zk-STARKs are highly scalable, post-quantum secure, and do not require a trusted setup, making them ideal for privacy-preserving applications in blockchain and beyond.


### Video Lessons (Original STARK101)

The original STARK101 tutorial has a series of videos [available here](https://starkware.co/stark-101/) to review. Slides and links (to this repositories' content) are also included.


## Workshop Structure

- Interactive Jupyter notebooks and Python scripts for hands-on learning.
- Slides and video lessons from STARK101, supplemented with our own material.
- Focus on the Fibonacci-Square sequence and STARK proof construction, with extra context and commentary.


## Run Locally

1. Install [Jupyter lab](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html)
2. `cd tutorial`
3. `jupyter lab NotebookTutorial.ipynb`


## Math Background

During the workshop you’ll generate a STARK proof for the 1023<sup>rd</sup> element of the FibonacciSq sequence over a finite field. In this section, we explain what this last sentence means.

### Finite Fields

In the tutorial we will work with a finite field of prime size. This means we take a prime number
_p_, and then work with integers in the domain {0, 1, 2, …, _p_ – 1}. The idea is that we can treat
this set of integers in the same way we treat real numbers: we can add them (but we need to take the
result modulo _p_, so that it will fall back in the set), subtract them, multiply them and divide
them. You can even define polynomials such as _f_ ( _x_ ) = _a_+ _bx_<sup>2</sup> where the
coefficients _a_,_b_ and the input _x_ are all numbers in this finite set. Since the addition and
multiplication are done modulo _p_, the output _f _ ( _x_ ) will also be in the finite set. One
interesting thing to note about finite fields, which is different from real numbers, is that there
is always an element, _g_, called the generator (in fact there is more than one), for which the
sequence 1, _g_, _g_<sup>2</sup>, _g_<sup>3</sup>, _g_<sup>4</sup>, ... , _g_<sup>p-2</sup> (whose
length is _p_ - 1 ) covers all the numbers in the set but 0 (modulo _p_, of course). Such a
geometric sequence is called a cyclic group. We will supply you with python classes that implement
these things so you don’t have to be familiar with how these are implemented (though the algorithm
for division in a finite field is not that trivial).

### FibonacciSq

For the tutorial we define a sequence that resembles the well known Fibonacci sequence. In this
sequence any element is the sum of squares of the two previous elements. Thus the first elements
are:

1, 1, 2, 5, 29, 866, ...

All the elements of the sequence will be from the finite field (which means that both squaring and
addition is computed modulo p).

### STARK Proof

We will create a proof for the claim “The 1023<sup>rd</sup> element of the FibonacciSq sequence is
…”. By “proof” we don’t mean a mathematical proof with logical deductions. Instead, we mean some
data which can convince whomever reads it that the claim is correct. To make it more formal we
define two entities: **Prover** and **Verifier**. The Prover generates this data (the proof). The
Verifier gets this data and checks for its validity. The requirement is that if the claim is false,
the Prover will not be able to generate a valid proof (even if it deviates from the protocol).

STARK is a specific protocol which describes the structure of such proof and defines what the Prover
and Verifier have to do.

### Want to Know More?

1. Nigel Smart’s [“Cryptography Made Simple”](https://www.cs.umd.edu/~waa/414-F11/IntroToCrypto.pdf)
   – Chapter 1.1: Modular Arithmetic.

2. Arora and Barak’s [“Computational Complexity: A Modern
   Approach”](http://theory.cs.princeton.edu/complexity/book.pdf) – Appendix: Mathematical
   Background, sections A.4 (Finite fields and Groups) and A.6 (Polynomials).
