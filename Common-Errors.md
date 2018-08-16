500 error when running the project:
On the toolbar, change "IIS Express" to ServerCore". Once you succeed you can switch back to "IIS Express", which is generally faster.

"'CreateModel' does not contain a definition for X" error when loading a page that was created with scaffolding  (basically the template is wrong):
https://stackoverflow.com/questions/46349821/asp-net-core-and-scaffold


There are a few issues inherent in having a website split across multiple projects. While this is work it to minimize duplicated effort (e.g. there's no need to build multiple author pages but different events need to be able to change their layout at the same time), it does mean that some of the automatic features aren't available for our solution (automatic address generation in particular).
https://www.blinkingcaret.com/2016/03/16/split-your-web-application-into-smaller-web-applications/