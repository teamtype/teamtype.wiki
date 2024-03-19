# Problem description

General goal: We want a realtime usuable application, with low latency, and allow smooth collaborative editing

(!) = important to us

## Metrics

Time-based:

- Low latency between users
- (!) Low latency for editor usage
- Fast startup of daemon and editors
- Fast initiation of new connections

Storage:

- Keep metadata storage low (seems non-issue in Y.js at least)

## Scenario parameters

- Support big files
	- Example: Big CSV files
    	- For reference: visidata needs ~15 s to open 400 MB CSV
        - Neovim struggles
    - Max file size: couple of MBs/couple of 10000 lines
    - nixpkgs: largest file 13 MB
    	- `all-packages.nix`: 1.3 MB
- (!) Support long editing traces
    - [Automerge edititing trace](https://github.com/automerge/automerge-perf/): 0.1 MB
- Support many files
	- Linux kernel: 1.6 GB source code size, 90k files
- Support group sizes of ~30 people

# Bottlenecks

Bottlenecks seem to appear in certain scenarios. Possible scenarios could be:

- Starting to write a new single document as a two-person team
- Note-taking in a couple of files in a small team
- Pair programming in the Linux kernel

Bottlenecks that could exist:

- Long CRDT history
	- Possible solution: Prune/throw away
- Calculating diffs
	- Possible solution: Cache things
    - Possible solution: Split content into blocks
- Converting editor's edits into deltas, and the other direction
	- Possible solution: Right now mostly an Neovim problem. Maybe we can find a better API.
    - Possible solution: Ropes/Rope-inspired datastructure
    	- Cache byte offset from beginning of file for each line
        	- or line lengths
            - or some tree structure

# Approaches

- Work structure
	- Don't add optimization at the very end of the project
    - How to not-prematurely optimize things?
        - "First make it work, then make it nice"
    - At the end of each milestone, check how bad things are
    	- That way, we can steer how much time to put into it
    - Dogfooding -> inefficiencies annoy ourselves first
- "Analyzing tools/viewing tools"
	- `ethersync stats`
    - to be able to see when there's complexity
- "Cleanup tools"
	- `ethersync gc`
- We have control over: Algorithms and data structures
	- Tool: complexity analysis O(...)
    - Avoid algorithms quadratic runtime or worse
- Not really control over users' scenarios
- Benchmarks!
	- Have scenarios with different parameters