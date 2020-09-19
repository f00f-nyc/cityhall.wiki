# City Hall Setting Server

City Hall is a tool to help organizations manage settings. 

Currently, there is no standardized way to do settings management. There are a few disjointed efforts, and they each have their own strengths and weaknesses. Mostly, companies have found a way to live with the lack of such a tool, and either relied on idiomatic, language-specific tools, or they've built and maintained their own tool for settings management from scratch.

City Hall gives everyone in the organization access to a set of tools which addresses their concerns. Business will want a simple website to administer settings for production, including things like an audit trail and permissioning. Quality assurance will want a way to maintain multiple versions of the settings simultaneously with the ability to easily switch between sets of related permissions. And, finally, development will want a simple tool which will associate a human-readable string to a setting, regardless of the environment it is running on.