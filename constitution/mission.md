# GameOnChat: Accurate Answers for Gamers, Every Time

GameOnChat (GOC) is a multi-agent RAG chatbot built on a single conviction: gamers deserve answers grounded in real data, not confident hallucinations.

## The Problem

Generic LLMs are broad by design. That breadth becomes a liability when a player asks about the exact chronology of the Halo universe, whether their GPU can run Cyberpunk 2077 at 1440p, or which RPGs scratch the same itch as Disco Elysium. These questions demand precision — specific lore details sourced from wikis, hardware benchmarks drawn from PCGamingWiki, recommendation logic tuned to individual taste. Without grounding, a general-purpose model fills the gaps with plausible-sounding fiction. For gamers, that fiction wastes time and erodes trust.

## The Solution

GOC routes every query to the specialist agent best equipped to answer it. A Router Agent reads the question and hands it off to one of three domain experts: the Lore Keeper, which answers questions about game universes from data scraped from Fandom wikis; the Gameplay Recommender, which curates personalized suggestions with explicit justifications; or the Hardware and Tech Support Expert, which compares a player's rig against real system requirements and delivers a clear verdict.

Each specialist agent operates against a purpose-built knowledge base pulled from authoritative sources — Fandom wikis, Steam, PCGamingWiki, Metacritic. The agents do not guess. If the answer is in the data, they retrieve it. If it is not, they say so.

## Who It's For

GOC is built for three types of players. The lore enthusiast who wants a deep, accurate answer about a game's story without opening fifty wiki tabs. The player evaluating their next purchase who wants a recommendation that accounts for their actual taste, not just aggregate review scores. The PC gamer who needs to know — before buying or downloading — whether their hardware can run a title and at what settings. All three deserve answers they can trust.
