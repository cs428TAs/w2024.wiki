Proposed by Nathan Walker (@NWalker1208).

I've seen various software companies provide websites for offering feedback and suggestions. Often, users can see what others have suggested and up-vote posts that speak to issues they themselves have experienced or that suggest ideas they find valuable. Sometimes, these platforms offer a basic system for finding similar posts, but I think it would be interesting to bring in natural language processing (NLP) and AI techniques to create a more powerful version of this.

By creating vector embeddings of posts, one could in theory approximate the degree to which each post relates to every other post. This could allow you to construct a loose network of all posts that have been made. By analyzing the network and the up-votes on each of the posts, you could find hotspots or clusters that represent areas of high importance. This type of analysis could be available to both users and administrators, and could be used to provide a visually interesting graph representation of related posts and popular topics. In theory, this system would also remove the need for users to check whether others have already given identical feedback. Rather, simply by posting their own feedback, it gets added to the network and contributes to the importance of the general topic.

This project would involve a few different components. There would need to be a backend which stores users posts and tracks clusters or trends in the network. Doing this efficiently may require some research into graph algorithms and vector databases. There would also need to be a frontend website or application which allows users to post feedback, upvote other users posts, view related posts, and see overall trends. Administrators could use the same interface, perhaps with additional controls for removing off-topic/inappropriate posts.

It would also be ideal if this platform could be white-labelled (i.e., visually customized) for whichever company wanted to use it.

### Interested Students

- Nathan Walker (@NWalker1208)

- Calvin Pugmire (@C4LV1NPU6)

- Daria Kukharuk (@kukharukdaria)
- Anson Savage (@ansonsavage)
- Arvi Haxhillari (@Arvi-H)