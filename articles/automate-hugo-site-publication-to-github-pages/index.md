---
title: "Automate Hugo Site Publication to GitHub Pages"
url: https://www.mizouzie.dev/articles/automate-hugo-site-publication-to-github-pages/
date: 2025-12-10
description: "How to automatically publish a Hugo site from a private repo to GitHub Pages for free"
tags: ["web dev","hugo","github","automation"]
related:
  - title: "Code Block Click Copy"
    url: https://www.mizouzie.dev/articles/code-block-click-copy/index.md
  - title: "How to make your GitHub project pop on social media"
    url: https://www.mizouzie.dev/articles/make-your-github-project-stand-out/index.md
  - title: "Optimise Your Hugo Site for AI Agents"
    url: https://www.mizouzie.dev/articles/optimise-your-hugo-site-for-ai-agents/index.md
  - title: "How to test protected functions with PHPUnit in your Laravel app"
    url: https://www.mizouzie.dev/articles/how-to-test-protected-functions-with-phpunit/index.md
  - title: "How to Unlock Formkit Multistep forms on a Laravel Inertia app with Vue 3"
    url: https://www.mizouzie.dev/articles/how-to-unlock-formkit-multistep-forms-on-laravel-inertia-app-with-vue-3/index.md
---

# Automate Hugo Site Publication to GitHub Pages

The main reason for Hugo's long lasting popularity is its blistering speed which is thanks to its simplicity. No matter how fast internet connections become, a static website will always load faster and feel smoother to the end user. And the simplicity is present throughout the entire experience when building a site with Hugo. So much so, that if you, the developer, are happy enough to have the site's guts and plans and absolutely everything out in the open, you can simply keep the code in a public repo on GitHub and make use of their GitHub Pages feature to serve your site. It's as easy as;

- write your article
- run `hugo` in the command line
- `git add . && git commit -m "new article" && git push`

And moments later, GitHub Pages is serving up your freshly built site, so long as you've told Hugo to build into `docs/` with `publishDir: docs` and pointed Pages at the `/docs` folder, as that's the only folder it'll serve from other than the root.

This is all great if you like to keep things simple. Typically though, we devs rarely do just that. Be honest. I had a little think about it and realised that if I wanted to have branches for features, draft articles, issues with swear words (because I'm only talking to myself), projects and plans, I would _much_ rather keep all that in a **private** repo. But then I'd have to pay to use GitHub Pages. Here is how I went about getting around that.

## Plan how to serve a Hugo generated site from a private GitHub repo on GitHub Pages

Every GitHub account gets a free URL that follows the schema

```
<username>.github.io
```

And when you create a repo with that URL as its name, GitHub treats it as your personal "user site" and serves whatever is on it straight from the root of that URL. No `/repo-name/` tacked on the end, so no faffing about with `baseURL` either. That's the public half sorted.

So the plan is two repos and one workflow;

- a **private** repo with the Hugo project and all the mess that comes with it, drafts, branches, sweary issues, the lot
- a **public** `<username>.github.io` repo that holds nothing but the built site
- a GitHub Actions workflow in the private repo that builds the site and pushes it across to the public one every time I push to `master`

GitHub Pages only ever looks at the public repo, so it costs nothing. The private repo gets a free allowance of Actions minutes every month, and a Hugo build that takes about 30 seconds barely makes a dent in it. Free _and_ private. Lovely.

I'll be honest though, I didn't go straight to the automated version. For nearly three years I did the publishing half by hand, on an old laptop running Linux. Build it, check it locally, push the output straight up to the public repo. Simple enough, except that for _years_ GitHub Pages was serving the site from an experimental branch rather than `master`, so that's where every deploy had to go, and the longer I left it between articles the more of that I'd forgotten and the easier it was to make a right mess of it. Something had to give.

So one night I sat down and automated the whole thing. The first version of the workflow went in at 02:41 and by ten past three the site was live from it. Nine commits in 26 minutes, one of which added a trigger and the very next of which took it straight back out again. In the same minute... It's not a big job, is what I'm saying.

Here's everything you need to do it yourself, in the order I'd do it if I were starting again.

## Why a GitHub App and not a personal access token

The only fiddly part of this whole setup is giving a workflow in one repo permission to push to another. Every workflow run gets a `GITHUB_TOKEN` handed to it for free, but it only works on the repo the workflow lives in. It can't push anywhere else. So we need something more, and there are three options;

- a **personal access token**, which works, but it's tied to your account and sits in your secrets for as long as you let it
- a **deploy key**, an SSH key added to the public repo, which also works, but it's another long-lived secret
- a **GitHub App**, which hands the workflow a fresh token on every run that can only touch the one repo and isn't tied to you at all

I went with the App, because that's _exactly_ what GitHub's own docs tell you to do. From [Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens);

> Personal access tokens are intended to access GitHub resources on behalf of yourself. To access resources on behalf of an organization, or for long-lived integrations, you should use a GitHub App.

A publishing pipeline that runs every time I push is about as long-lived an integration as it gets. The Actions docs are even more direct about it, under [Granting additional permissions](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token);

> If you need a token that requires permissions that aren't available in the GITHUB_TOKEN, create a GitHub App and generate an installation access token within your workflow.

The personal access token only gets a mention after that, as the "alternatively". And the real clincher for me is that the token an App hands out [expires after 1 hour](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app). So even if one somehow leaked, it'd be dead within the hour. Far tighter.

## Set up the public GitHub Pages repo

1. Create a new **public** repo named _exactly_ `<username>.github.io`. Tick "Add a README" while you're there, because the workflow is going to check out a branch from this repo and it needs something on it to check out.

2. Take note of what the default branch is called. New repos get `main` these days, mine is older and uses `master`. Whichever it is, it has to match the `ref:` in the workflow later on. My very first version said `main`. Nine minutes later there was a commit called "Change branch name"...

3. In the repo's Settings > Pages > Build and deployment, set the source to "Deploy from a branch" and pick that branch and the `/ (root)` folder. Make sure it's the _same_ branch the workflow pushes to. After years of Pages quietly serving from an experimental branch, trust me on this one.

![GitHub Pages Build and deployment settings, with the source set to Deploy from a branch, the master branch and the root folder](https://www.mizouzie.dev/images/automate-hugo-pages-settings.png)


4. If you've got a custom domain, it goes in the same Pages settings, plus some DNS records with whoever you bought the domain from. GitHub explains the records far better than I could in [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

Then back over in your private Hugo repo, two small things.

5. Set `baseURL` in your config to `https://<username>.github.io/`, or your custom domain if you've got one.

6. Add an empty file at `static/.nojekyll`.

That last one deserves a bit of explaining. When Pages deploys from a branch, it runs Jekyll over whatever's in that branch first, and Jekyll will happily convert any file that starts with front matter. Plain Hugo HTML mostly gets away with it, so you can go a long time without noticing. I went about a year. Then my site started outputting files that _did_ start with front matter and Jekyll got its hands on them... An empty `.nojekyll` switches Jekyll off entirely, and because it lives in `static/` it ends up in every build.

## Create the GitHub App

1. Go to your account's Settings > Developer settings > GitHub Apps > New GitHub App. Give it a name and a homepage URL (your site's address will do, it just wants _something_).
2. Untick "Active" under Webhook. It doesn't need one.
3. Under Repository permissions, set Contents to "Read and write". Nothing else. Once it's installed, GitHub shows this as "Read and write access to code", so don't panic when you see that below.

![The installed GitHub App's permissions, read access to metadata and read and write access to code](https://www.mizouzie.dev/images/automate-hugo-app-permissions.png)


4. Under "Where can this GitHub App be installed?", choose "Only on this account", then create it.
5. On the App's General page, copy the Client ID and scroll down to generate a private key. That downloads a `.pem` file, so keep it somewhere safe for a minute.
6. From the App's Install App page, install it on your account, choose "Only select repositories" and pick just `<username>.github.io`.

![The GitHub App's repository access settings, with Only select repositories chosen and just the github.io repo selected](https://www.mizouzie.dev/images/automate-hugo-app-install.png)


Then in your **private** repo, go to Settings > Secrets and variables > Actions and add two repository secrets;

- `APP_CLIENT_ID`, the Client ID you copied
- `APP_PRIVATE_KEY`, the entire contents of that `.pem` file, header and footer lines included

![The private repo's Actions repository secrets, APP_CLIENT_ID and APP_PRIVATE_KEY](https://www.mizouzie.dev/images/automate-hugo-secrets.png)


That's the App done. It can now push to your site repo and nowhere else.

## The GitHub Actions workflow

This lives in your private repo at `.github/workflows/publish.yaml`;

```yaml
name: Build and Deploy Site

on:
  push:
    branches: [master]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source
        uses: actions/checkout@v7

      - name: Install Hugo
        uses: peaceiris/actions-hugo@v3
        with:
          hugo-version: "latest"

      - name: Mint a token for the site repo
        id: app-token
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ secrets.APP_CLIENT_ID }}
          private-key: ${{ secrets.APP_PRIVATE_KEY }}
          owner: <username>
          repositories: <username>.github.io

      - name: Checkout site repo into public/
        uses: actions/checkout@v7
        with:
          repository: <username>/<username>.github.io
          ref: master
          token: ${{ steps.app-token.outputs.token }}
          path: public

      - name: Build
        run: |
          hugo --cleanDestinationDir
          echo "<your-domain>" > public/CNAME

      - name: Commit and push
        run: |
          cd public
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          git add .
          git diff --cached --quiet || git commit -m "Deploy $(date)"
          git push
```

Going through it from the top;

1. **Triggers.** It runs on every push to `master` in your private repo. If that repo's default branch is `main`, change it here, or the workflow will just sit there never running and never telling you why. `workflow_dispatch` adds a "Run workflow" button in the Actions tab too, which is handy for redeploying without having to make a commit.

2. **Checkout source.** Pulls down your Hugo project. If your theme is a git submodule, add `submodules: recursive` here. If it's a Hugo Module like mine, it needs Go, which the `ubuntu-latest` runner already has, so there's nothing to add.

3. **Install Hugo.** `latest` does what it says, which _does_ mean a new Hugo release could break your deploy without you changing a thing. Pin a version if that worries you. Mine's on `latest` and I'm _probably_ going to regret that one day.

4. **Mint a token for the site repo.** This is the App at work. It swaps the Client ID and private key for that one hour token, limited to the repo in `repositories:` and to the permissions you gave the App.

5. **Checkout site repo into public/.** Here's the neat bit. It checks your public repo out _into_ `public/`, which is exactly where Hugo builds to anyway, so the build lands straight in a working copy of the site repo, ready to commit. `actions/checkout` also keeps the token it was given in that copy's git config, so the push at the end goes out as the App. Swap `ref: master` for whatever your public repo's branch is called. That's a different `master` to the one in the trigger, so check both.

6. **Build.** `hugo --cleanDestinationDir` clears out anything that's no longer part of the build, so deleted posts actually disappear from the live site. It leaves dot-directories alone, which is how `public/.git` survives, but it'll delete any stray file it doesn't recognise...

>WATCH OUT!
>
>`CNAME` counts as a stray file. Pages keeps your custom domain in it, so if the build deletes it, the custom domain goes with it. Hence the `echo` line in the Build step, writing it back after every build. I found this out the hard way at 03:02, and the commit is called "Put back CNAME".
>
>No custom domain? Leave the `echo` line out altogether, or Pages will try to serve your site from whatever you put in there.

If you'd rather not hardcode the domain in your workflow, you can do what I do and pull it out of `baseURL`, so it only ever lives in one place. It does assume your `baseURL` starts with `https://` and ends with a `/`, like mine. If it doesn't, the `sed` won't match anything and you'll end up with an empty `CNAME` and no custom domain;

```sh
hugo config | grep baseurl | sed -n "s/.*https:\/\/\([^']*\)\/'.*/\1/p" >> public/CNAME
```

Or, simpler still, drop a `CNAME` file into `static/` and Hugo will copy it into every build for you.

7. **Commit and push.** The runner has no git identity of its own, so it needs a `user.name` and `user.email` before git will let it commit anything. Without them, git stops dead and says "Please tell me who you are". Which, as it happens, is also the name of one of my commits from that night.

   The `git diff --cached --quiet ||` in front of the commit means it only commits when the build actually changed something. Without it, git refuses to make an empty commit and the whole run goes red, which is exactly what happens if you hit that "Run workflow" button on a site with nothing new to deploy.

## Push it and watch

Commit the workflow to your private repo, push to `master` and open the Actions tab. The whole run takes about 30 seconds. Your public repo gets a fresh `Deploy <date>` commit, Pages runs its own little deployment over there, and a minute or so later your site is live.

From then on, the public repo's history is nothing but deploy commits. Nobody needs to read it, and you never need to touch it again.

## To wrap up

Remember the steps from the top of this article? Now there's two;

- write your article
- `git add . && git commit -m "new article" && git push`

No `hugo` to run, no branch to remember, and everything else, the drafts, the branches, the sweary issues, stays private where it belongs.

This is just the working version though, not the fully locked down one. You can go a lot further and make it properly tight and secure by running [zizmor](https://github.com/zizmorcore/zizmor) over the workflow and following its advice. But that's a whole article of its own, and if I'm honest it's the bit I enjoy most, so I'll be writing that one up separately...

In the meantime, go and make that repo private. Nobody needs to read your issues. They _definitely_ don't need to read mine.
