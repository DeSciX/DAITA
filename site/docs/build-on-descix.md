# Build on DeSciX

Anyone can build an app on DeSciX: a knowledge base people can ask, a web site, a backend service,
or all three. You build with the same published tools every developer uses, the `@descix/cli`
command line and the `@descix/app-sdk` web toolkit from npm, and an AI coding agent such as Claude
Code can do most of the work for you.

## What you get

- A knowledge base: you list the documents in your repository that belong in it, and the platform
  turns them into a chat that answers from them and names its sources.
- A web site, served inside the DeSciX app shell at your app's own address,
  https://APP_ID.descix.net/ with your app's id in front. The shell adds Powch sign-in, the wallet
  sidebar and the chat beside your pages; your site does not build any of that.
- An optional backend service, reached at your app's address under `/api/`.
- A place in a community: every app belongs to one community, and its users and the community's DIP
  and token economy come with it.

## The path

1. Install the command line, or run it without installing:
   `npx -y -p @descix/cli descix --help`.
2. Ask it how to do what you want: `descix tell-me-how "build a knowledge-base app"`. This is the
   first command to run; it answers from the platform itself.
3. Sign in with `descix login`, which opens Powch for your passkey.
4. Create your app from your repository's root, for example
   `descix app init -a egpt-myapp -c egpt` for an app named `myapp` in the EGPT community. An app
   id is the community id, a hyphen, and a short name without hyphens. Any signed-in member can
   create an app in a community, and names are first-come.
5. Publish your knowledge base with `descix kb corpus sync`, your site with `descix site upload`, and
   try your app locally first with `descix serve`.

## Where the details are

- The app developer runbook takes an app from `app init` to a published, listed app:
  https://descix.net/prod/daita-docs/site/app-sdk/app-developer-runbook.html
- The developer documentation, with its own chat that answers from it, is the `daita-docs` app:
  https://daita-docs.descix.net/
- Platform basics, the identity model every developer should know first:
  https://descix.net/prod/daita-docs/site/architecture/platform-basics.html
