A user completes the prompt *“Write a short story about ____”*. The prompt is given to ChatGPT which writes a short story, creates a title, and summarizes the main points in each sentence/paragraph. The main points are given to Dall-E to get pictures. The story and pictures are put together into a scrollable book. 

I’ve already experimented with using the OpenAI API to write little stories like this and it works pretty well. We could definitely make this into a fun little app. [Here is an example story I created](https://drive.google.com/file/d/1ghUS5ZIRs7CRDVHo6RJE5H6aNEx6ntUN/view?usp=drive_link). The prompt was "Write a short story about seagulls defending earth from aliens." 

The only downside is using the OpenAI API costs money, but it shouldn’t be too much hopefully. When I was experimenting with generating storybooks last spring, I estimated the cost to be about 10 cents a story. So during dev we would want to avoid calling the OpenAI API when not necessary. 

### Possible additional features:
* Select what kind of style the images should be.
* Export the story to a pdf or something. 
* Option to regenerate an image they don’t like. 
* Have the user login with their own OpenAI account rather than using mine hardcoded in. 

**Submitted by:**
Jacob Brown

**People interested:**  
Calvin Pugmire  
Zach Driskill  
Weston Smith
