# Owner setup checklist

These steps are yours to do; an AI agent only prepared the files. Each value you collect is a public identifier, not a secret.

## 1. Create the repository

1. On GitHub, create a **public** repository named `venus-discussions` under `n-socnet`. Giscus cannot show a private repository's discussions to visitors.
2. Copy everything in this folder (`README.md`, `CODE_OF_CONDUCT.md`, `SETUP.md`, `giscus.json`, and the `.github` folder) into the new repository's root and commit it.

## 2. Turn on Discussions and create the categories

1. In the repository, open **Settings → General → Features** and tick **Discussions**.
2. Open the **Discussions** tab and edit the categories. Create exactly these five:

| Name | Format | Slug (must match) |
|---|---|---|
| Page comments | Announcement, so only maintainers and giscus can start threads | `page-comments` |
| Proposals | Open-ended discussion | `proposals` |
| Reviews | Open-ended discussion | `reviews` |
| Q&A | Question / answer | `q-a` |
| Announcements | Announcement | `announcements` |

GitHub attaches a form template to the category whose slug matches the file name, so `proposals.yml` and `reviews.yml` only work if those two categories have the slugs `proposals` and `reviews`. Delete or rename GitHub's default categories so these five remain.

3. Open **Issues → Labels** (or `https://github.com/n-socnet/venus-discussions/labels`) and create two labels named exactly `proposal` and `review`. The two forms apply them to new posts, and GitHub skips a label that does not exist.

## 3. Install the giscus app

1. Open https://github.com/apps/giscus and choose **Install**.
2. Select **Only select repositories** and choose `venus-discussions` only.

## 4. Get the two Giscus ids

1. Open https://giscus.app and enter `n-socnet/venus-discussions` as the repository. It should say the repository is eligible.
2. Choose the category **Page comments** and the mapping **Specific term**.
3. At the bottom, the page shows a script. Copy the values of `data-repo-id` and `data-category-id`.
4. In `venus-project-atlas/js/community-config.js` paste them into `giscus.repoId` and `giscus.categoryId`.

## 5. Hypothesis notes

Passage notes work for everyone in Hypothesis's **public layer**, whose notes are released under CC0. A group is optional.

1. Create a free account at https://hypothes.is.
2. Optional: create a group named **Venus Atlas**. Ordinary accounts can create **private** groups only (members join by invite link). Open groups, which anyone can read, are created by Hypothesis for partner organizations, so ask them if you want one. Check their current group help page first.
3. In `venus-project-atlas/js/community-config.js`, paste the group's id into `hypothesis.groupId` and its address (or invite link) into `hypothesis.groupUrl`. If you use the public layer only, set `groupUrl` to `https://hypothes.is/` so passage notes switch on: any filled value turns them on.

## 6. Polis (optional)

1. Try to create a conversation at https://pol.is and confirm that a student archive qualifies for the free plan. If it does not, leave `polis.conversationId` empty and the vote stays "Coming soon".
2. Seed it with 10 to 15 short starter statements about the hybrid AI design on the Future AI page, then copy the conversation id into `polis.conversationId`.

## 7. Proposals link

Copy the **new discussion** address for the Proposals category (it looks like `https://github.com/n-socnet/venus-discussions/discussions/new?category=proposals`) and paste it into `proposalsUrl` in `community-config.js`.

## 8. Test after launch

When `venus.n-socnet.io` is live, test each level once as a signed-out visitor and once signed in: comments, passage notes, the vote and the proposal form. Confirm that threads appear only on the live site, which `giscus.json` enforces.

## Kill switch

Emptying a value in `community-config.js` and deploying again returns that level to "Coming soon".
