# Overview
You can only edit these options if you are an admin.

You can either code up an actual resource or you can paste raw HTML into home content of your event (an admin only ability)<br/>
If both are included, <span style="font-weight:600; color:red"> the raw HTML takes priority</span>.

# Updating homepage using resources
1. Add html as a file called "HomePartial.cshtml" to code in a folder [ServerCore/Pages/Resources](https://github.com/PuzzleServer/mainpuzzleserver/tree/main/ServerCore/Pages/Resources). <br/>
For the sake of this example, say that you added it to the folder "pd2023"
2. Go to the site --> Event --> Details --> set "HomePartial" field to be your folder name.<br/>
![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/4121745/c763aa9d-110e-4fc4-a3cd-5599398b77cc)

# Updating homepage using homepage HTML
We generally prefer that you update the resources because any admin can update this.
However, this is great for a quick and dirty homepage without any code check in.
1. Go to site --> Event --> Details --> set "HomeContent" field to be html of your choice<br/>
![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/4121745/99612cff-1273-4a12-b72a-d20dd94df1dd)
