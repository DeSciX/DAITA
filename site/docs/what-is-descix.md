# What is DeSciX?

DeSciX, the DEcentralized SCIence eXchange, gives open source an economic model. Researchers and
creators usually give their work away, and the value it creates accrues somewhere else. On DeSciX,
contributors share in what their contributions are worth: their work is tracked as Digital
Intellectual Property (DIP), and each community has its own token.

DeSciX is organised like a university. Communities are its colleges and departments; apps are what
they produce and run (courses, libraries, simulations, research tools, services); knowledge bases are
their source material.

## Communities

A community is a group that owns a body of intellectual property, its apps and its token.

- Every community has exactly one token, an ERC-20 contract on the Polygon blockchain. The
  community's id is its token symbol in lower case: the token EGPT is the community `egpt`, the
  token DAITA is the community `daita`.
- A community is itself an app, its default app, with the same id. The EGPT community's default app
  is the EGPT library at https://egpt.descix.net/.
- `daita` is the DeSciX community itself: its token is DAITA, and its default app is the one you are
  talking to at https://descix.net/. There is no community or app named `descix`; DeSciX is the
  brand.
- Participation runs under the DeSciX Community License and Membership Agreement (DCMA), a
  real-world IP license. Your rights in a community come from that agreement and from what you
  hold an entitlement to on the platform; holding a token does not by itself grant a license.

## Apps

Every app belongs to exactly one community. An app has a knowledge base you can ask in chat, and can
also have a web site and a backend service. A community's other apps are named after it, for example
`egpt-frqtl` (the FRQTL physics engine, https://egpt-frqtl.descix.net/) and `daita-docs` (the
developer documentation, https://daita-docs.descix.net/).

Each app has its own address, https://APP_ID.descix.net/ with the app's id in front, for example
https://egpt.descix.net/. The store at https://descix.net/ lists the communities and apps.

## Knowledge bases and answers

An app's knowledge base is a set of documents its authors publish. When you ask an app a question,
it retrieves passages from those documents and answers from them, naming the documents it drew on,
so you can check the answer against its sources.

## Signing in: Powch

Powch is DeSciX's sign-in and wallet. Your passkey (Face ID, Touch ID, Windows Hello or a security
key) is your identity; there is no password. The same passkey secures a self-custody wallet: your
keys are derived on your device and are never sent to DeSciX. Every app on DeSciX shows the Powch
sidebar, so one sign-in works across all of them.

## Credits

Running AI is what the platform pays for, so AI use is what it meters, in US dollars, by actual
usage. Browsing communities and apps and asking how the platform works are free; asking an app's
knowledge base draws on your credit balance. A free daily credit applies to your first metered
call each day, and you can buy credits by card, one dollar of credit for each dollar paid. The full
description is at https://github.com/DeSciX/DAITA/blob/main/docs/credits.md.

## DIP and tokens

DIP is Digital Intellectual Property: a license and royalty right in a community's IP, and a
real-world asset, the way a copyright and its license are. Contributions and work for a community
earn DIP under that community's own rules, and the community pays out pro rata to the DIP its
members have earned, in its token. How that works is in "DIP, tokens and credits".

## Where to go next

- Ask a community: the EGPT library at https://egpt.descix.net/ is the showcase community.
- Use DeSciX from Claude: in Claude Code, run `/plugin marketplace add DeSciX/DAITA`, then
  `/plugin install daita@daita` and `/descix-setup`. Setup creates your account, connects the
  DeSciX connector (https://descix.net/mcp) and costs nothing.
- Build an app: see "Build on DeSciX".
