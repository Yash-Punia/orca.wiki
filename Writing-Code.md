Get those hacker glasses, its time to code! 🕶️ 

Hope you were able to figure out the previous challenge, and create a new `svelte` file for your new button component. If not, don't worry let's take it one step at a time. 

### Creating a new Button Component

As you can see in the `+page.svelte` file, the buttons are being imported from `lib/components/design/buttons` directory.
```
buttons
|---blueRounded.svelte
|---greenFlat.svelte
|---index.js
|---purplePlain.svelte
```
This directory contains
- All the individual button components which are displayed on the website
- `index.js` which is used to create the `buttons` array which is used for displaying the components

Add a new file and name it as you like! Let's go with `blackOutline.svelte`. 

### Writing the code for our button

This is where your code will go. There are numerous designs on the web and you should be as creative as you want. I'll be using the basic HTML and CSS for this guide, so it will be easy for you to follow along. 
```
<div>
    Button
</div>

<style>
    div {
        cursor: pointer;
        transition: all;
        width: fit-content;
        padding: 0.3em 1em;
        border: 2px solid black;
        border-radius: 0.5em;
        transition-duration: 0.3s;
    }
    div:hover {
        background: black;
        color: white;
    }
</style>
```

If you check the website, and you don't see your button up there. It's working correctly!
Since we haven't added our button to the `buttons` array till now. Go to the `index.js` file and open that up.

### Challenge for You

This time, there won't be a solution. More often than not, you have to be looking at someone else's code and take ideas from it. Understand what the existing code is doing, and incorporate your own code in it. Your task is to add your own button component to the `buttons` array, and you'll be able to see your own button on the website. 

If all goes well, the button pops up like this

![image](https://user-images.githubusercontent.com/21677583/195115888-42b3768a-c72e-48e2-9adb-e6d17aa0330a.png)

Well done, everything's looking great now 🎉.

But wait, its still on your local right. Let's use the power of **git** to push our code on our remote repository and finally create our pull request

