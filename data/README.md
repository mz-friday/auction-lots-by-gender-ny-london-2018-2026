# lots.parquet

One row per lot, 45,884 lots in 370 sales, with 50 columns. The sales are contemporary art auctions at Christie's, Phillips and Sotheby's in London and New York, March 2018 to November 2026.

An empty cell means the value was not published or could not be read.

## Sale

| Column | What it holds |
|---|---|
| `house` | Christie's, Phillips or Sotheby's. |
| `sale_id` | The house's own identifier for the sale. Use it to group lots by sale. |
| `sale_title` | The sale's title as the house gave it. |
| `sale_date` | The date of the sale, as year-month-day. |
| `sale_location` | London or New York. |
| `tier` | `marquee` for the main evening and day sales of each season, `mid-season` for the smaller sales between them, `outside tiers` for six sales that fit neither. Those six are Phillips' July sales in New York from 2023 to 2026 and two Sotheby's sales of 2020 that mixed art of several periods. |
| `sale_type` | `evening`, `day`, or `evening and day` where a house ran them as one sale. Empty for mid-season sales and for Phillips' four July sales. |

## Lot

| Column | What it holds |
|---|---|
| `lot_number` | The lot number in the sale. Text, because some carry a letter. |
| `lot_url` | The lot's page on the house's site. Use it to check a row against the source. |
| `title` | The title of the work. Empty for 361 withdrawn Phillips lots, where the house replaced the lot's page with a placeholder. |
| `medium` | The medium as the catalogue words it. |
| `is_painting` | True where the medium is paint on a support such as canvas, linen, panel, board or metal. Works on paper, prints, photographs and sculpture are false. Empty where there is no medium recorded. |
| `creation_year` | The year the work was made, as the catalogue gives it. |
| `height_cm`, `width_cm`, `depth_cm` | Dimensions in centimetres. Depth is given for few lots. |
| `signed` | `true`, `false`, or `unknown` where the catalogue text does not say. |
| `signature_type` | How the work is marked, such as `signed`, `incised` or `stamped`. More than one is joined with a semicolon. |
| `signature_location` | `front`, `reverse`, `other` or `unknown`. |
| `signature_text` | The catalogue's sentence about the signature, as printed. |

The four signature columns are filled for Christie's and Phillips and empty for Sotheby's.

## Artist

| Column | What it holds |
|---|---|
| `artist_id` | One identifier per artist across all three houses. It is the Wikidata identifier where the artist was matched there, and `name:` followed by the name where not. Empty for joint works and for lots with no named artist. |
| `artist_name` | The artist's name in one spelling across houses. |
| `is_joint` | True where the lot is by two or more artists working together. |
| `artist_gender` | `male`, `female`, `non-binary`, `trans female`, `trans male` or `two-spirit`. Joint works list each artist's gender, joined with a semicolon, with a blank where one is not recorded. Eight joint lots by a duo or collective carry one label for the group. Gender is never inferred from a name. |
| `gender_source` | Where the gender came from. `Wikidata`, `Wikidata, confirmed manually`, `manual` for a decision made by hand, `manual, overrides Wikidata`, `researched from published source` with `clear` or `probable`, or `mixed` for joint works. |
| `gender_basis` | For the few artists whose label needed more than a database match, what the label rests on, such as the artist's own statement. |
| `artist_birth_year` | The artist's year of birth. One year per artist. Where the houses disagree, it is the year on most of the artist's lots. |
| `artist_death_year` | The artist's year of death, chosen the same way. Empty for living artists and where it is not recorded. |
| `artist_nationality` | Country of citizenship from Wikidata. More than one is joined with a semicolon. On joint works the artists are separated by `\|`, with a blank where one is not recorded. |
| `instagram_followers` | Followers of the artist's Instagram account, where one was found. Read for 1,420 of the 4,089 artists. |
| `instagram_read_on` | The date the follower count was read, between 29 November and 2 December 2026. |

## Estimate and result

All amounts in this group are in the currency of the sale.

| Column | What it holds |
|---|---|
| `currency` | `GBP` for London, `USD` for New York. |
| `estimate_low`, `estimate_high` | The two ends of the house's published estimate. Estimates do not include the buyer's premium. |
| `estimate_mid` | The middle of the estimate, (low + high) / 2. |
| `status` | `sold`, `unsold`, `withdrawn`, `result hidden` where the house removed the result, or `outcome unclear` for 4 Sotheby's lots. The house shows those 4 as not sold, although bidding passed the low estimate with the reserve met. `docs/known_issues.md` lists them. |
| `bid_count` | The number of bids, where the house shows it. Sotheby's, and Phillips sales of 2026. |
| `top_bid` | The highest bid the house shows for the lot. It differs from `hammer`, which exists only for lots that sold.<br><br>For Sotheby's 1,523 unsold lots, 2019 onwards, it is the last bid before the lot was passed, and is always below the low estimate. It is also given for the 4 lots with status `outcome unclear`, where it is above the low estimate.<br>For Phillips 1,516 lots, 2026 sales only, sold and unsold: Of the 1,271 sold lots, 1,266 have a hammer, and it equals the top bid on 1,244.<br>**Christie's** Not shown because not published. |
| `reserve_met` | Whether bidding reached the reserve. Sotheby's, and Phillips sales of 2026. |
| `price_with_premium` | The published price, which includes the buyer's premium. |
| `hammer` | The hammer price, which is the winning bid before the premium. Empty for a sold lot where no reliable hammer could be established. |
| `hammer_source` | `published` where the house published the hammer price. `derived, round` where it was worked back from the price with premium using the house's fee table. |
| `margin` | `hammer` divided by `estimate_mid`. A value of 1.2 means the lot sold 20% above the middle of its estimate. This is the main measure in the essay. |

## In US dollars

| Column | What it holds |
|---|---|
| `usd_rate` | US dollars per unit of the sale's currency on the day of the sale, from the Federal Reserve H.10 release. It is 1 for New York sales. |
| `hammer_usd` | `hammer` multiplied by `usd_rate`. Not adjusted for inflation. |

## Used in the essay

The essay's sample is the lots where `tier` is `marquee`, `made_1945_or_later` is true, `not_artwork` and `design_object` are false, `artist_gender` is male or female (trans men and trans women included), and `artist_id` is filled.

| Column | What it holds |
|---|---|
| `made_1945_or_later` | True where the work was made in 1945 or later. It is taken from `creation_year`, or from the artist's birth year where that alone settles it. Empty where it could not be settled. |
| `not_artwork` | True for lots that are not works of art, such as books and memorabilia. |
| `design_object` | True for furniture, lighting and other design. |

## Record

| Column | What it holds |
|---|---|
| `page_date` | The date of the web page this row was taken from, so the row shows the lot as the house's page stood on that day. For the live site and the signed-in results page it is the day the page was collected, in late November 2026. For an Internet Archive copy it is the date the archive saved the page, which can be months or years earlier. The archive hands back the saved copy nearest to the date requested, so the true date can be a few days either side. `page_date` and `page_source` are empty for 577 Phillips lots where the date of the page was not recorded, 520 of them in the four July sales in New York. |
| `page_source` | Where the page came from. `live site` is the house's own site. `Internet Archive copy` is a saved copy of the house's page at web.archive.org. `signed-in results page` is a Sotheby's results page that only shows prices to a signed-in account. |

## Coverage to know about

- **Hammer prices** Christie's, most Phillips sales and Sotheby's sales before November 2019 publish only the price with premium, so their hammer prices are derived, by taking the buyer's premium back off the published price using the house's fee table for the date and city of the sale.
- **Unsold lots** The houses did not all show unsold lots before March 2022, so compare unsold rates across houses only from then.
- **Sotheby's detail** Of Sotheby's lots, 99.6% have a medium, 98.5% a year made and 81% dimensions.
