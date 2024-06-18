Welcome to the Obsidan-Styles wiki!

![GitHub package.json version](https://img.shields.io/github/package-json/v/tkottke90/Obsidan-Styles)

This contains details about using the Obsidian Styles Repo in your own Obsidian Project.  Currently the project contains the following directories:

- `src` - Which contains a collection of common css snippets I use.  You can read about the CSS Snippets system in the [Obsidian Docs](https://help.obsidian.md/Extending+Obsidian/CSS+snippets)
- `scripts` - Which contains a collection of scripts that I use with the [Templater](https://silentvoid13.github.io/Templater/introduction.html) plugin to further automate my notebook

--- 

# Download Instructions

I have provided a couple of options for setting up in Obsidian.  The easiest is to go to the [releases](https://github.com/tkottke90/Obsidan-Styles/releases) page and download the latest tar file.  This archive contains all the files in the `dist` directory and can be dropped immediately into your Obsidian Snippets folder (`<Obsidian Directory Location>/.obsidian/snippets`).



The files have already been built.  To set this up on your computer, first clone the repo:

```bash
git clone https://github.com/tkottke90/Obsidan-Styles@v1.0.0
```

Then simply run the `deploy` command:

```bash
npm run deploy
```

> If it is your first time running the script you will prompted to provide your Obsidian vault location.
> 
> ```bash
> $ npm run deploy
> @tkottke90/obsidan-styles@1.0.0 deploy
> source ./bin/deploy.sh
> 
> What is the location of your Obsidian Vault? 
> ```
>
> The script will create a `.obsidian` file in the root directory so that you wont be asked again

This script will copy the files from the `dist` directory to the `.obsidian/snippets` folder inside of your Vault directory.  If you have not already created this folder, it will be created for you.