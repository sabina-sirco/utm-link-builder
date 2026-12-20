# UTM link builder

A simple browser tool for marketing teams that builds UTM campaign links with one naming rule, so sales in GA4 and in the web shop can be traced to the right channel.

**Live page:** https://sabina-sirco.github.io/utm-link-builder/

## Why I built it

When several people create campaign links, the same channel ends up written as "Facebook", "facebook" and "fb", and GA4 shows them as three different sources. Paid sales then land in "direct" or "other", and it becomes hard to compare ad platform results with real orders. This tool gives the whole team the same format without having to remember the rules.

## How to use it

1. Choose where the link will be used: Google Ads, Facebook or Instagram ads, LinkedIn ads, a newsletter, an organic post or a partner website.
2. Paste the page address and fill in what is promoted, the audience or market, and the month.
3. Copy the link, or save it to the list. The saved list can be copied straight into Google Sheets or Excel.

Source and medium are filled in for each channel. The tool changes everything to lower case, replaces spaces with underscores, turns č, ć, š, ž and đ into plain letters, and warns about common mistakes, such as a page address that already has UTM tags. For Meta ads there is a dynamic option, where Meta fills in the real campaign and ad names itself.

## Naming rule

`utm_campaign` = what is promoted + audience or market + month, for example `winter_sale_ba_2026-12`.

| Channel | utm_source | utm_medium |
|---|---|---|
| Google Ads | google | cpc |
| Facebook ads | facebook | paid_social |
| Instagram ads | instagram | paid_social |
| LinkedIn ads | linkedin | paid_social |
| Newsletter | newsletter (or the tool's name) | email |
| Organic social post | facebook, instagram, linkedin | social |
| Partner website | partner name | referral |

## Built with

Plain HTML, CSS and JavaScript, no frameworks. I wrote it with help from Claude (AI). Saved links stay in the user's own browser. The example values use a made-up shop.

---

Sabina Sirćo · [LinkedIn](https://www.linkedin.com/in/sabina-sirco/) · [Ad results vs real sales](https://sabina-sirco.github.io/ad-results-vs-sales/)
