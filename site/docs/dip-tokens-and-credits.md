# DIP, tokens and credits

DeSciX has three things of value: DIP, which records what a contribution is worth to a community;
each community's token, in which a community pays out; and credits, which pay for AI use on the
platform.

## DIP: Digital Intellectual Property

DIP is intellectual property: a license and royalty right in a community's IP, and a real-world
asset, the way a copyright and its license are. DIP is also a product a community can sell: when a
community's rule says so, buying into the community earns DIP.

### Mining DIP

A community counts DIP with its own ledger, a practice called DPoW accounting.

- A community names the apps it trusts to report work. Each of those apps is a source.
- A source reports the work its nodes did, in work units. A node is whatever does the work for that
  source, for example a machine in a compute swarm.
- The person who runs a node is its operator. An operator binds a node to their own DeSciX account
  with a one-time code the source shows them, and from then on the DIP that node mines accrues to
  them. Work done while a node is bound counts for the operator who held it at the time the work was
  done.
- The community's rule turns work units into DIP, and can set caps per source and per operator.
  Every community writes its own rule; the platform supplies none.
- The ledger is append-only: a row of DIP is never edited, and a correction is a new row that
  reverses it.

### Getting paid

DIP is paid out the way a music rights society such as ASCAP pays its members: it tracks use, and
pays each member pro rata to their share. Each month the community closes a period. That period's
pool of the community's tokens is split among operators in proportion to the DIP each accrued in it,
the split is approved, and each operator's share becomes an offer of the community's tokens to them.

An app shows its own users what they are mining: their DIP, their expected DIP, and the community's
totals. From the command line, `descix stats -c egpt` prints your standing in the EGPT community.
Besides DIP, a community can count REP (reputation for engagement) and REF (referrals).

## Tokens

Every community has exactly one token, an ERC-20 contract on the Polygon blockchain, named by its
symbol: DAITA for the DeSciX community, EGPT for the EGPT community. A token's supply and the amount
in circulation are public on Polygon, and an app can show them, along with the token's price, to its
users.

Rights come from the DeSciX Community License and Membership Agreement (DCMA), a real-world IP
license, and from the entitlements you hold on the platform. The chain is how value settles, not
where rights live: holding a token does not by itself grant a license. Under the DCMA, distributing
a community's IP or apps outside the DeSciX platform carries a 10% royalty on the related gross
revenue, payable in DeSciX or the community's tokens unless otherwise approved.

## Credits

Running AI is what the platform pays for, so AI use is what it meters, in US dollars, by the actual
usage of each call, the way an AI API bills.

- Free: connecting the DeSciX connector, asking the platform how to do something (`tell_me_how`),
  and browsing communities and apps.
- Metered: asking an app's knowledge base. Every answer reports its own usage.
- A one-time welcome credit is granted when your account finishes setup, and a free daily credit
  applies to your first metered call each day. They come from two separate platform-funded pools.
  When the daily credit's pool is empty the platform says so, and buying credits still works.
- You can buy credits by card: one dollar of credit for each dollar paid.
- Your balance is `get_credit_balance` in the connector (`descix credits balance` on the command
  line), and every grant, debit and purchase is a row in your credit history (`descix credits history`).

The full description of credits is at https://github.com/DeSciX/DAITA/blob/main/docs/credits.md.

Credits and tokens are separate: credits pay for AI use on the whole platform; a community's token
is that community's own.
