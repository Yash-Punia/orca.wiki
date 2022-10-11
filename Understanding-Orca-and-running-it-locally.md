Time for a test run 🚗 

### npm scripts and package.json

> All this is optional info, and can be skipped if you want

Open up `package.json` in your code editor, and you can seee the your metadata of the project including dependencies, title, etc. There's one section of `scripts` also which has various entries like build, dev, start etc.

This package.json file will be found in almost every web project and you can check it out to see how the project is built for production, or maybe tested for development only. 

```
{
	"name": "orca",
	"version": "0.0.1",
	"private": true,
	"scripts": {
		"dev": "vite dev",
		"build": "vite build",
		"preview": "vite preview",
		"check": "svelte-kit sync && svelte-check --tsconfig ./jsconfig.json",
		"check:watch": "svelte-kit sync && svelte-check --tsconfig ./jsconfig.json --watch",
		"lint": "prettier --plugin-search-dir . --check . && eslint .",
		"format": "prettier --plugin-search-dir . --write ."
	},
	"devDependencies": {...
}
```

You can test any individual script command using
```
npm run <command>
```
and it will run the mapped command in `package.json`

### Running the project

Type in `npm run dev -- --open` to start the server and open the project in a new browser tab

> -- and --open are flags which are provide extra information to our npm script. Here, it is telling to open the website in new tab

Congratulations, you have successfully started a local server, and the project is up and running.

### Understanding Orca

Orca is a SvelteKit project. It has many directories, config files, and what not to make sure the svelte app runs seamlessly. To any new developer, including me, its a lot to take in. The first important step here is to find out the starting point of our app.
- C++ projects have `void main()` function as the starting point, and you can navigate from there the code flow of the whole project
- Most web apps have an `index.js` or `app.js` or a different extension from which the web app starts

These are just some examples, for SvelteKit, the application starts from `src/routes/+page.svelte`

![image](https://user-images.githubusercontent.com/21677583/195100563-8af17d80-bac5-40f9-b39b-c1e94b608989.png)

### Power of Svelte

This is the code explanation of above snippet, so it is skippable, but continue reading if you want to understand what's going on!

- Svelte enables us to use javascript, html and css in the same `*.svelte` file. The `<script>` tag contains the js, the rest of the body is simple HTML tags and we can include `<style>` tag for css. (However, we are using TailwindCSS here)
- If we remove all the css classes from the markup we have a very easy to understand hierarchy 
```
<div>
     <h1>Buttons</h1>
     {a loop for all the button components}
</div>
```
- The loop or `{#each}` is a feature of svelte which basically loops over array variables and renders HTML components accordingly. Read the [official docs](https://svelte.dev/docs#template-syntax-each) to know more
- As you can see we are importing a `buttons` array which contain individual Button components. 

### TODO

Our main task at hand is now - 
- Create a new Button component
- Add that component to the `buttons` array 
- Test the new component

### Challenge for You

Navigate to the correct directory, which contains all the buttons and create a new file for your new button component