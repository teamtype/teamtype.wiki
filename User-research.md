## 2023-11-23: User with a "pair programming" use case

- Why are you interested in our solution? Use cases?
	- pair programming from home (99% the same colleague)
    - be able to show code read-only -> can use over a lower bandwidth, compared to a screen share
- User is curious: How will it work?
	- Follow-up question: What happens in the event of conflicts?
- What should the workflow be like?
	- [magic wormhole](https://github.com/magic-wormhole/magic-wormhole) approach
- What features would you need?
	- being on the same host would also be okay, but then they'd like to use at least two Vim instances
    - how much do you use Vim-magic + IDE-like-plugins?
    	- none, as far as he knows
    - be able to see other people's cursors (also in visual mode)
    	- If there are several, maybe use color coding
        - Be able to show a legend in the status bar
    - be able to follow a person
    - Vim specifics
        - be able to see what the other person is typing at ex commands
        - be able to see the mode from the cursor shape -> for example, underline
    - undo per person?
    - disconnect from sync to work in peace
    - web sharing of the content
- Sync files that are not open in editors?
    	- e.g. ctags? swap-files?
- Have an .ethersyncignore, to not share them at all
- How does the interaction with Git repos work?
	- A creates commit, B puts editor in background
    - Sync content of .git? objects + refs?
- What would be a convenient way to install the software?
	- Vim plugin, install via plugin manager
    - Daemon: Maybe directly through the plugin?
    - Server: via Debian package
- What level of auth/encryption would you like?
    - at work, the software is hosted in the company network
    - Protection against accidents and stupidity
    - sees two scenarios: Company network + read-only public
- What would be your next best solution? Have you already used something similar?
	- dev server => same tmux session + same vim
    	- Currently, are there any plugins that change anything in the background (like linters)? -> Nope
    - tmate? -> user also tried it once, did not work, but not clear why.
- What risks do you see for this project?
	- Dealing with build artifacts? Restricting to non-binary things?
    	- opt-in?
    	- Restricting to files that have already been opened?
    - Dealing with file operations? Moves?
    	- Voting?
	- Many users, many wishes => what is configurable, are there reasonable defaults? (risk: config hell :D)
    - What about non-compatible editors?
- Who else should we talk to? Which people/groups?
	with nobody :D (user remarks that this is a selfish/joking answer)
    
### Main findings

- Exclude edge cases through a minimalist approach that excludes file types (swap files, binaries)
- Interesting use case: working on the same host -> one daemon, multiple editors
	-> secure solution
- peer-to-peer pair programming: no server needed for pair programming, works peer to peer
- Challenge: Vim plugin installs daemon directly (completely vim-centric)
	- Not sure if we want that?
- Do we want to focus on the pair programming approach first?

## 2023-12-14: User with a "community notes" use case

- What does your use case look like?
	- writing texts + conceptual notes, as well as minutes of meetings
    - a wiki has great usability "even for non-nerds"
    - a wiki is for more permanent things, but isn't consistently transferred to
        - e.g., each meeting has a "book" in the wiki, with pages for individual protocols
    - People get quick access to pads, which should be deleted faster, instead of keeping it for a long time
    - the wiki is a bit more "gatekept" (for data protection)
    - 100 accounts in the wiki, almost never more than 10 (2-3 people taking minutes)
- What does your setup look like?
    - Etherpad installation
    - Bookstack wiki software
    - some areas of the site use an oauth plugin
    - htaccess with a global password
    - Wiki has accounts
- Do you need editing functionality (like "suggest changes" etc)?
    - not necessary, that becomes too complex
- Wish list:
    - collaborative writing + editing drafts
    - author colors
    - wysiwyg should be available
    - very simple usability
        - e.g., in the pad => store save points easily
- What is the most annoying about your setup?
    - wysiwyg cannot be turned off in the wiki
    - no author colors in hackmd
- If there was an alternative, how would it be practical for you to install it?
    - docker container :) (podman/kubernetes)
        - can be built regularly, good for security
        - backups from container host
- User sees conflict between real-time editing + version history
- Suggestion: Try out Confluence, and its "publish mechanism"
- Many solutions are overengineered (e.g., "many 'larger' wikis fit into a SQLiteDB")

### Main findings

- Very easy usability is important for this use case (where mostly non-technical people work together)
    - That includes a wysiwyg interface
- Use case seems similar to what the Ink & Switch prototype "Upwelling" supports