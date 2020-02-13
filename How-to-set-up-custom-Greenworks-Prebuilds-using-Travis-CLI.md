### Requirements
* [GitHub Desktop](https://desktop.github.com/) Software
* [Notepad++](https://notepad-plus-plus.org/downloads/) Software
* [Travis CLI](https://travis-ci.com/) Account

## 1. Preparing Files
1. **GitHub Fork** [Prebuilds](https://github.com/ElectronForConstruct/greenworks-prebuilds) (Keep the name!)
2. **GitHub Fork** [Greenworks](https://github.com/greenheartgames/greenworks) (Any name!)
3. **Clone** your Prebuilds Fork locally using **GitHub Desktop**
4. **Switch** to the `master` **branch** if required
6. **Open** the _.travis.yml_ file using **Notepad++**
7. **Edit** _line 63_ and **replace the URL** with your custom **Greenworks Fork** URL <br> (Example: `  - git clone https://github.com/TheRealDannyyy/Steam4C2-Custom-Prebuilds greenworks`)
8. **Open** the following files in **Notepad++**: 
- _gh.js_ [greenworks-prebuilds\utils]
- _Readme.md_ [greenworks-prebuilds]
- _Package.json_ [greenworks-prebuilds]
9. For each file in **Notepad++**: <br>
Search > Replace... > Find what: "electronforconstruct" > Replace with: #Your Account Name# (e.g. TheRealDannyyy) > Replace All
10. **Save changes** for each file (_.travis.yml_; _gh.js_; _Readme.md_; _Package.json_)
11. **_OPTIONAL:_** Update Steamworks files inside the SDK.zip, if required by your custom Greenworks Fork

## 2. Preparing Travis CLI
1. **Activate GitHub Apps Integration** for [Travis CLI](https://travis-ci.com/account/repositories)
2. **Select** your GitHub **Greenworks Prebuilds Fork** Repository
3. **Navigate** to: More Options... > Settings... > Environment Variables
4. **Generate a new token** on [GitHub](https://github.com/settings/tokens/new) with the **name** `GH_TOKEN`
5. **Copy** the given **token value** (optional: back it up it inside a local text file)
6. **Add** new _Environment Variable_ on **Travis CLI** with the **name** `GH_TOKEN` and the given **token as the value**
7. **Add** another _Environment Variable_ with the **name** `ZIP_PASSWORD` and the [requested](https://github.com/ElectronForConstruct/greenworks-prebuilds/issues/new?assignees=Armaldio&labels=new+release&template=request-a-new-release.md&title=) password as a value

## 3. Pushing Travis CLI Builds
1. **Go to GitHub desktop** and _commit + push_ the file changes
2. **Travis CLI** will now **build** your prebuilds (check under "build history" tab for your repository)
3. **Cancel build process** by pressing the "X" in the build "history history" tab
4. **Navigate** to: More Options... > Settings... > Cron Jobs
5. **Select** your _branch_, _interval_ and _always run_ (this will automatically build files)