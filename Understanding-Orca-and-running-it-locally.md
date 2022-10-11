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

Congratulations, you have successfully started a local server, and the project is up and running. Time to dig in and start coding!
