---
bibliography:
- references.bib
---

In this report, a security protocol, Zero-knowledge proof, used in
cryptography is studied in the scope of the term project. A
zero-knowledge proof(protocol) based on graph isomorphism problem is
analyzed, implemented, experimented and benchmarked with different
parameters. The protocol is shown to result correctly in finite time.
For implementation, Ad Hoc Computing (event-driven component) model,
created by Prof. Dr. Ertan Onur, is used. A network topology with two
communicating parties is created, and the security protocol is
implemented in the application layers. For benchmarking, random graphs
with varying number of nodes are created and tested to evaluate the
working-time of the protocol.

# Introduction

In cryptography, a zero-knowledge proof(ZKP) is an interactive protocol
between a prover and a verifier without the need for a trusted third
party, which allows the prover to persuade the verifier of the truth of
a statement while exposing no extra information other than the truth of
the statement [@JMEST2016]. Some applications of ZKP in real life
includes Blockchain Technology, Zk-SNARKs, Zcash and Authentication
Systems [@Appl2019]. In this report, a zero-knowledge proof based on
graph isomorpishm problem is studied. The organization of the rest of
the report is as follows: in sections 2 and 3, detailed information on
ZKP, graph isomorphism problem and ZKP based on graph isomorphism
problem is given. In section 4, implementation details of the protocol
is explained. In section 5, test benches and the results are presented.
Finally in section 6, a brief conclusion about the protocol and the
study is given. The video of the presentation is
[here](https://youtu.be/UmqtjYJ90Zs).

# Background

## Zero-Knowledge Proof

Zero-knowledge proof systems were introduced by Goldwasser, Micali and
Rackoff in 1985 [@Introduced1985]. A zero-knowledge proof is an
interactive protocol between two communicating parties, a prover and a
verifier. As an input, both parties have a statement that may or may not
be true. Additionally, the prover claims to have a secret information
which proves that the statement is true. The prover's purpose is to
persuade the verifier that the statement is true while also ensuring
that no information, the secret information, other than the statement's
truth is exposed through the protocol.\
The verifier asks the prover a question, and if the prover knows the
secret information, s/he can can answer the question correctly. If the
prover does not know the secret information, s/he has some chance of
answering correctly. If this procedure is repeated for some number of
times, at each time, the chance of prover's answering correctly
decreases. In the end, after some number of trials, if the prover
answers all of the questions correctly, the verifier can be convinced
that the prover indeed knows the secret information, and the statement
is indeed true.\
The verifier in the ZKP protocol is unable to learn anything from the
procedure. Since of repetitive challenge response actions, the prover
cannot impersonate the verifier, and the verifier cannot impersonate the
prover to a third party because the verifier will always have just one
value, which will always be inadequate to find or calculate the prover's
secret [@ResearchGate].\

### Two balls and the color-blind friend

The working principles of a zero-knowledge proof can be further
explained using the following example. This example is from
[@ColorBlind]. Assume Bob is colorblind in Red(R) and Green(G) (but
Alice is not), and Alice has two identical balls in R and G. They are
identical, and Bob doubts that they can be distinguished. Alice only
wants to show Bob that they are in different colors, she doesn't want to
reveal which one is the R and which one is the G ball. Bob takes the two
balls from Alice, and places them behind his back. Bob then grabs one of
the balls from behind his back and displays it. Then he puts it back
behind his back and again exposes just one of the two balls at random
with the same probability. He then asks Alice, \"Have I changed the
ball?\" All of this is then performed as many times as necessary. Of
course, Alice can tell if he changed the balls by looking at the colors.
On the other hand, if they were the same color and hence
indistinguishable, there is no way Alice could predict correctly with a
probability greater than %50. If this procedure is repeated several
times (e.g. 10 times) the probability that Alice predicting correctly
until the last repetition is $\frac{1}{1024}$. Hence, Bob can be
convinced that the balls are indeed different colored. This is
zero-knowledge proof, since Bob will never learn which ball is green or
red, he does not gain the secret knowledge of how to differentiate the
balls, but he is convinced that the balls are indeed different colored.

## Graph Isomorpishm

In graph theory, an isomorpishm between graphs G and H is a bijection,
one-to-one correspondence, between the vertices of G and H. Two graphs,
G = ($V_1, E_1$), and H = ($V_2, E_2$) are isomorphic if there exists a
mapping, or in the context of this study a permutation, $m$ from $V_1$
onto $V_2$ such that ($m$(v), $m$(w)) is an edge in H ,whenever (v,w) is
an edge in G.

![Graph Isomorphism](https://github.com/cengwins/ahc/blob/master/docs/figures/isomorphism.png){#fig:my_label}

The above figure taken from [@IsomorphismFigure] is an example to
understand the concept clearly in the scope of this report. In this
example, graphs G and H are isomorphic with a permutation, (a:1, b:6,
c:8, d:3, g:5, h:2, i:4, j:7), which maps vertices of G onto vertices of
H. It's not easy to create a practical method for determining if two
graphs are isomorphic or not, however there are efficient algorithms for
some simple classes of graphs (such as planar graphs). For hard graphs,
however, there are techniques with exponential upper bounds on time.
However, Brendan McKay's nauty package is known to be the most efficient
algorithm [@ResearchGate].

# Zero-Knowledge Proof based on Graph Isomorphism

## The Algorithm

There are two graphs $G_1$ and $G_2$, such that $G_2$ is created by
relabeling the vertices of $G_1$. Hence, these graphs are isomorphic and
there exists a permutation $s$, such that $s(G_1) = G_2$. In
zero-knowledge proof based on graph isomorphism problem, the graph pair
$G_1$ and $G_2$ is the public key, and the permutation $s$ used is the
secret key, which only the prover knows. So, Public Key = ($G_1, G_2$),
Secret Key = $s$. The algorithm goes as:

-   1\. Prover randomly creates a permutation $p$, which is different
    from the secret key, to obtain an isomorphic graph H, over graph
    $G_1$, $p(G_1) =$H.

-   2\. Prover sends this new random graph H to the verifier.

-   3\. Verifier in return sends a random number x from the set {1,2}.

-   4\. If x=1, the prover sends $x = p^{-1}$ to the verifier.

-   5\. If x=2, the prover sends $x = p^{-1} o$ $s$ to the verifier.

-   6\. If x=1, Verifier checks if $x(H) = G_1$, and grants access to
    the prover accordingly.

-   7\. If x=2, Verifier checks if $x(H) = G_2$, and grants access to
    the prover accordingly.

This is repeated for some number of rounds, as the prover has
$\frac{1}{2}$ chance of being lucky, without the knowledge of the secret
key. After 10 rounds, the confidence level of the verifier is
approximately 99.99% [@ResearchGate].

## Narrative Walk-through

Both the verifier and the prover have the public key, and only the
prover has the secret key. The prover wants to persuade the verifier
that, the two graphs in the public key pair are indeed isomorphic,
without revealing the permutation. The prover creates a random
permutation, and creates a new random graph H on graph $G_1$. The prover
then sends this new graph to verifier, and the verifier in return either
wants the prover to prove that this graph is isomorphic with $G_1$ or
$G_2$. According to the verifier's choice, knowing the secret key, the
prover sends the corresponding permutation to verifier, and this whole
process is repeated several times, so that the verifier can be
convinced. This is zero-knowledge proof, since the verifier does not
learn the secret permutation, however, in the end s/he is convinced that
two graphs are indeed isomorphic.

# Implementation

As stated in the abstract, implementation of zero-knowledge proof based
on graph isomorphism have been performed using Prof. Dr. Ertan Onur's
event-driven component model for creating a topology with two
communicating nodes. From this point on, the prover is named Peggy, and
the verifier is named Victor. Implementation details are given below.

## Node Object

Node object is inherited from ComponentModel. There are two node objects
created for the prover Peggy, and the verifier Victor. Both of these
objects consist of an application layer, a network layer, a link layer
and the component itself at the very bottom. The zero-knowledge protocol
for graph isomorphism is implemented in the application layers of the
nodes. Hence, there are two different application layer implementations
for parties Peggy and Victor. The messages are created in the
application layer, passed to the network layer, then passed to the link
layer. Finally, through the associated channel between the two nodes,
the messages passes to the connected node, and reaches the application
layer through link and network layers. Application layer is where the
messages are created and handled in the implementation of this protocol.
There are several application layer message types to handle the events,
which are given below:

-   GRAPH\
    This message type is used when Peggy sends a graph to Victor.

-   PROVE\
    This message type is used when Victor wants Peggy to prove the
    isomorphism of graphs.

-   PERMUTATION\
    This message type is used when Peggy sends Victor the permutation
    that proves the isomorphism in return for Victor's proof request.

-   GRAPHREQUEST\
    This message type is used when a trial is finished, and Victor wants
    an another trial, he sends a new graph request to Peggy.

### ApplicationLayerPeggy

Peggy, as the prover, has the public key and the secret key. Upon
initialization, Peggy creates a random graph on $G_1$, with a random
permutation, and sends this graph to Victor with the message type GRAPH.
When Peggy receives the proof request from Victor, according to the
choice of Victor, she sends the corresponding permutation, with the
message type PERMUTATION. If Victor requests a new graph, Peggy creates
a new random permutation and a new graph, and sends the graph with the
message type GRAPH.

### ApplicationLayerVictor

Victor, as the verifier, has only the public key. When Victor receives
the first random graph from Peggy, he makes a random choice on the set
{0,1}, and according to his choice, he sends Peggy a proof request
either with the graph $G_1$ or $G_2$ respectively, with the message type
PROVE. After Victor receives the corresponding permutation from Peggy,
he uses the graph Peggy sent previously, and check the isomorphism
between this graph and the graph he chose for Peggy to prove. If the
isomorphism is proved correctly, he sends a new graph request to Peggy,
with the message type GRAPHREQUEST, if there is still a need for an
another trial. If the number of trials is enough for Victor to be
convinced, the communication finishes. If the permutation Peggy sends
results incorrectly, Victor cuts off the communication immediately.

## Networkx

For studying graphs and networks, there is a Python library Networkx.
There are several functions in the implementation for generating a
random graph, generating a random permutation and generating an
isomorphic graph with a given permutation. For all of them, this library
is used.

# Conclusion

In conclusion, in this report, I have studied a cryptographic method,
zero-knowledge proof based on graph isomorphism. I have given a brief
information on zero-knowledge proofs, graph isomorphism, and introduced
the algorithm of zero-knowledge proof based on graph isomorphism. I
discussed and implemented the algorithm, and tested the working time
using various graphs. For implementation, I used Prof. Dr. Ertan Onur's
Ad Hoc Computing (event-driven component) model to create a topology and
created the implementation on the application layers of the nodes in the
topology. As a result of the experiments, we can conclude that this
protocol allows agreement between two parties without a third trusted
party.
