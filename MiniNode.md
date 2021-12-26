# Stacks MiniNode proposal

## Background
Attacking Stacks scaling problems with a decentralized and simple "mini node" approach

Problems with developing dApps on Stacks:
- [Scaling problems](https://forum.stacks.org/t/api-performance-hiccups-analysis-12-20-2021/12744)
- The [StacksJS API](https://github.com/hirosystems/stacks-blockchain-api) lacks key features, and is difficult to host or hack on
- Lack of third party infrastructure providers such as Alchemy/Infura/TheGraph in Eth-land

We propose to solve these problems for a subset of ReadOnly queries:
- provide a stacks 'mininode' that syncs with the main blockchain
- A simple enough codebase that any JS dev can clone and set it up locally
- it will provide a Read Only API to the synced blockchain data
- Keep the codebase simple enough so that people can send PRs for specific query features
- If successful, companies could host a version or extend to make infura/alchemy like services

We propose a mini-node that will use public APIs to keep a synced copy of the blockchain events in a local DB, and a JS/TS API to query this DB.

This does *not* include a full-running local blockchain node. That is the part of the iceberg below the waterline. We just provide higher level access to the transactions data and state.

We propose using accessible technologies and keeping the code-base easy to contribute to, and instantly useful to the non-core dev teams building NFT and other projects.

## Project Overview: 'MiniNode'
Running a [full local node](https://docs.hiro.so/get-started/running-api-node) is possible, but a huge amount of devops work to just build your own dApp.

For most apps, we don't need to run such a node, we just need to be able to query the data.

The mininode will use the 'firehose' API:

https://stacks-node-api.mainnet.stacks.co/extended/v1/tx

And poll for new transactions.

It will just store these raw TXs into a mongoDB collection.

Then we can make more granular queries into the DB for all the data such as "TXs that contain a specific token ID" or "TXs per contract"


### Event based "subscriptions"

Additionally any 'new' transactions found on each poll of the firehose will go into a separate [capped collection](https://docs.mongodb.com/manual/core/capped-collections/).

This allows us to a [Tailable Cursor](https://docs.mongodb.com/manual/core/tailable-cursors/), to call our dApp when new data is received.
We can use standard JS event emitters to provide a pub/sub or sockets API to calback our dApp only when there are relevant events.
Of course a fallback query can also be done if the listener stopped listening.

This would massively lessen strain on the main stacks API nodes, as there would be no need for dApps to keep polling for changes.

Additionally we can setup granular filters as Mongo queries, eg just listen for new TXs on a specific contract or wallet.

### Data storage
While mongo has some shortcomings for complex relational queries, it's well suited for storing the blockchain transaction log.

Additionally we could destructure the data somewhat, separating the incomning firehose TX log into queryable Contracts / Tokens / Users collections.


### Query structure

We'll provide a number of basic REST endpoints for queries we cannot currently get from Stacks JS API
- Transactions on a contract
- Owners list for an NFT token


## Analytics

We could also add some simple analytics, eg if people want to see how many transactions are being made on a specific contract.
MongoDB provides a decent high-performance aggregation pipeline for these type of queries.


## Scope
The project is deliberately limited to NOT become a sprawling megaproject.
- poll the official Stacks API for new transactions
- store those in a local mongoDB
- clients can query the local DB directly
- or subscribe to events for changes they're interested in

We will provide a basic client UI to allow you to pass parameters to pre-built queries, but not a full-blown web UI for building these queries.

## Budget and milestones

> What grant amount are you seeking?
> How long will the project take in hours?
> If more than 20, please break down the project into milestones, with a clear output (e.g., low-fi mockup, MVP with two features) and include the estimated work hours for each milestone.

Total Grant Request: 5000 STX

M1: ~3 weeks
- detailed tech spec
- schema documents
- 1 week period for community review
- 1000 STX

M2: ~3 weeks
- polling API
- data schema (contracts/tokens/wallets)
- storing in mongoDB
- querying local DB
- docs on how to set this up locally
- hosted 'staging' public deploy of the service
- 3000 STX

M2: ~3 weeks
- event based pub/sub API
- tailable cursor collection
- Overview UI to see the status
- UI to pass params to preset queries
- possible example of an analytics query (stretch)
- 2000 STX


## Team
[DCsan](https://github.com/dcsan) will provide the architecture and DB schemas, data structures, based on other existing projects.

For the main work there is not much stacks specific knowhow needed: It's polling an API, storing the documents and making a query UI, like normal a web API.
It might be a good opportunity to bring a skilled web2 developer into the stacks ecosystem.

There are a number of people across different stacks NFT projects who've expressed interest and might fit the bill.


## Risks

### duplication of effort
We could be 'front running' some features that will eventually make it into the main Hiro API?
But we can provide a quick testing ground and see what people are hacking out, then Hiro can consider if they want to add those features.
Or provide some friendly competition with a much simpler stack to validate ideas and increase overall velocity and adoption.
A 'stacks lite' dev environment to test ideas out.

### not handing "write" transactions.

It's out of scope to handle writing, since there is no real scaling benefit. Those need to be pushed to the mainnet anyway.
This could be in the long-term future considered as type of "optimistic" transactions where we just write locally so a UI can show it's a write-request, and then wait for a confirmation but that's far beyond scope of what we need for pain points today. But this kind of work on scaling the stacks ecosystem does play into 2022 [scaling topics for Stacks](https://stacks.org/scaling-stacks) like [appChains](https://gist.github.com/jcnelson/c982e52075337ba75e00b79942164e31)


## Roadmap and future extensions

- support [microblocks](https://github.com/hirosystems/stacks-blockchain-api/pull/612)
- open-source analytics using MongoDB aggregation pipeline and JS charts
- Discord or Twitter bot - for example to tweet out when sales happen on a contract
- NPM module for the API to make it easy to query to public deployed instances
- Docker setup for people who want to run it locally with minimal setup

- 'state' concept. we could provide a more intelligent processing of the data eg to make tracking all the owners of a token contained in a "Contract' db collection.

- calling smart contract Read only functions for syncing state. Some internal data, eg for variables contained within the blockchain might need to call read-only functions on the blockchain itself. The TX data doesn't provide this information.
These are (recently) *very* slow - from 5s to a couple of minutes. In our (@EscapeLabs) current apps we do some of these calls to sync internal data, but we could consider an effective cache for this data here too.

## Fully Open Source
This project will be developed fully in public open-source repositories.


## Community and supporting materials

The need for this project arose while developing a couple of other Stacks ecosystem projects.

### [LayerC](https://stan.escapelabs.xyz/setup)
This is a bot to verify and track token ownership inside a discord community. We let users type `/verify` to login with their stacks wallet, and prove they own a token.
The problem is that we have to scrape the user's entire wallet, for ALL tokens.
Additionally we need to then somehow watch for changes on a range of tokens to see if they keep holding it.
When you have a community with 10K users, its' very hard to continually poll the blockchain for updates.
https://stan.escapelabs.xyz/setup

We've already used this bot for CrashPunks launch and Project Indigo for wallet verification, with more features coming in early 2022.
This is the main focus for myself @dcsan  but i need the infrastructure features here to support more realtime updates, and so I thought about a more general and open sourced solution that would be useful to others.

### [dCards](https://www.dcards.art/)

This project allows you to send an NFT token to another user as a Gift.
For this we need to track if the other user has "claimed" the token.
So we need to listen for events on a specific contract.


## More notes

- View this here:
https://github.com/EscapeLabs/Stacks-Grants/wiki/MiniNode

- clone the wiki proposal locally:
git clone git@github.com:EscapeLabs/Stacks-Grants.wiki.git

## DataFlow

## Submitted by
David 'DC' Collier
- https://twitter.com/DCsan
- https://dc.rik.ai
- https://github.com/dcsan
