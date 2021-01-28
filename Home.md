# Welcome to ParallelCoin Wiki

## Legacy

The original version of the Parallelcoin client and wallet lives inside [pod](https://github.com/p9c/pod) here: [https://github.com/p9c/pod/tree/master/legacy](https://github.com/p9c/pod/tree/master/legacy).

This project was immediately abandoned by its original creator shortly after release in early 2014. In June, 2015, users on the Bitcointalk forum, specifically initiated by [@marcetin](https://bitcointalk.org/index.php?action=profile;u=89796) who is also here on github: [https://github.com/marcetin/](https://github.com/marcetin/), started planning an upgrade for the chain.

Some time later, in mid 2018, after searching for developers to update the network, they found [Loki](https://github.com/l0k18) to build an upgrade to the network. As at writing, now 2 1/2 years later, the release is almost ready. Bear in mind that Loki had not built any large application before and was quite new at programming in Go when he started, and there has been big funding problems and quite some part of that 2 1/2 years Loki was unable to work at all due to this and problems with immigration. 

Note that until there is funding Loki has moved to part time working on this project, though he means to finish it as soon as possible, and thus all this work to promote and provide information to investors about what is being done and what is planned. It is likely that if all the expenditure was counted, so far the project has directly consumed about EUR20k, which is of course peanuts for a big software project.

The original version has a serious bug with its difficulty adjustment that makes it unable to adjust to large changes in hash power, and over time this has led to a steady lengthening of the block time, as at 2019 it was already around 12 minutes.

So, the Plan 9 Hard fork was begun:

## Phase One of Plan 9 (Plan 9 from Crypto Space Hard Fork)

Phase one is both the debut of the developers and administrators working on the project, their current career thesis, and aiming to render the ParallelCoin blockchain up to date as a simple payment network with limited currency issuance, and improving security against malicious miners and promoting maximal wide distribution of the tokens to improve the 'currency area' driving adoption.

- long division based proof of work (CPUs have the fastest dividers)
- shorter block times - 68 seconds (to improve distribution with big miner userbase)
- 9 different, prime based parallel block schedules with proportional rewards (to reduce timing attack surface)
- multicast based mining control system for mining farms (preshared keys just like wifi)
- cross platform GUI wallet with access to all necessary features (windows, mac, linux, bsd at first, then android and iOS)

Phase one is about taking the *token* from Parallelcoin network, upgrading its payment processing network protocol with the above improvements, and starting to introduce users to the idea of a blockchain system as being the centre of an operating system.

## Phase Two of Plan 9 (You will be assimilated)

In this phase we completely rewrite the protocol using all of the best available knowledge to create the first fully asynchronous blockchain system that is built to be extended and can integrate and encompass every other platform into its base should the users want the integration. This allows instant cross-chain atomic swaps from the ground up, and introduces the idea of a universal blockchain framework that forms a protocol for integrating other protocols. Hence the reference to the Borg.

For more details about Spore, see the [The Spore Protocol](The-Spore-Protocol). 

![![Spore Protocol Ontology Diagram](https://raw.githubusercontent.com/p9c/pod/master/docs/ontology.svg)](https://github.com/p9c/pod/blob/master/docs/ontology.svg)

You can find the beginnings of the implementation here: [https://github.com/p9c/spore](https://github.com/p9c/spore) 

