# Loved or Punished: what 84,769 Amazon reviews say about energy gels and hydration drinks

My final project for AI and Data Analysis at UT Austin McCombs (Fall 2026), written as a memo for a marketing team.

I run and I swim open water. When I choose a gel for a race, the first thing I ask is whether my stomach will handle it. Texture comes next, then energy, and flavor comes almost last. I wanted to know if the reviews agree with me.

**Read the memo:** [`memo/Loved_or_Punished_memo.pdf`](memo/Loved_or_Punished_memo.pdf) (the summary is page 1)

## The question

What makes an endurance athlete love or punish an energy gel or a hydration drink, and what should a brand do about it?

## The data

84,769 Amazon reviews of 1,053 products from brands like GU, Huma, SiS, Honey Stinger, Gatorade, Nuun, Liquid I.V., Tailwind and Skratch Labs, written between 2005 and 2023. They come from [Amazon Reviews 2023](https://amazon-reviews-2023.github.io/), a public research data set from the McAuley Lab at UC San Diego.

I started with 86,120 reviews and removed 769 duplicates, 474 reviews of 28 products that were not gels or drinks (phone cases and herbal teas that matched a brand name), and 108 reviews with no text.

## What I did

| Step | How |
|---|---|
| Build the data set | Filtered three Amazon categories by brand and product type ([`00_build_dataset.ipynb`](notebooks/00_build_dataset.ipynb)) |
| Clean and describe | Duplicates, wrong products, empty reviews, missing prices; distributions of ratings, brands, years, review length and price |
| Tag what each review talks about | Keyword lists for eight attributes: stomach, muscle cramps, texture, energy, flavor, price, recommendation and packaging |
| Check the tags | Read random samples of tagged reviews and counted how many were right |
| Find the athletes | A second keyword list for reviews that mention training or racing |
| Weigh the attributes | A linear regression of the star rating on the attributes, one for gels and one for hydration |

The analysis is in [`01_analysis.ipynb`](notebooks/01_analysis.ipynb), in Python (pandas, matplotlib, statsmodels).

## What I found

**Gels and hydration drinks have different buyers.** 36.5% of gel reviews mention training or racing, against 4.2% of hydration reviews. For Tailwind it is 52%. For Gatorade it is 1.7%.

![Share of each brand's reviews that mention training or racing](figures/07_athlete_context_by_brand.png)

**In gels, the stomach and energy decide the rating.** A gel review that mentions the stomach is 0.24 stars higher, and one that mentions energy is 0.19 higher. Texture (-0.18) and price (-0.15) are punished. Flavor appears in 53% of gel reviews and has no significant effect.

**In hydration, people love a drink that stops cramps and gives energy** (+0.38 and +0.29 stars). They punish texture, stomach problems and flavor.

**The biggest punishment is packaging.** Leaks and damaged packs appear in only 2 to 3% of reviews, but those reviews are 1.7 to 1.9 stars lower.

![Regression coefficients by attribute, for gels and hydration](figures/08_regression_coefficients.png)

## What I would tell a brand

1. Fix packaging and shipping first.
2. Gel brands: lead with "easy on the stomach" and energy, and work on texture, before launching new flavors.
3. Hydration brands: talk about cramps and energy. Mass brands have a small group of very satisfied athletes they could serve better.

## What I learned

- **Read the data before you trust the code.** My first keyword list for "stomach" was right in only 2 of 10 reviews. "Heavy" was catching heavy boxes, and "cramp" was catching leg cramps. After I fixed it, it was right in 6 or 7 of 10.
- **One word can mean two things.** I was thinking of stomach cramps. In hydration reviews, "cramps" almost always means muscle cramps, and it is a compliment. That became its own attribute.
- **A keyword tells you the topic, not the opinion.** In gels, reviews that mention the stomach are more positive, because people write "no stomach issues". In hydration they are more negative.
- **Some things I believe, the data could not prove.** I think performance athletes are not very price sensitive and that elite athletes influence what others buy. Reviews are written after the purchase, so they cannot show that. Both stayed as hypotheses.

## Limitations

- The keyword lists were checked with small samples (10 reviews) for three attributes only. Flavor, price, recommendation and packaging were not checked.
- The regression shows association, not cause, and its R squared is low (0.10 for gels, 0.07 for hydration).
- Only Amazon in the United States, only people who chose to write a review, and the data stops in September 2023.
- Hydration is 90% of the reviews, so every comparison is made inside each segment.

## How I used AI

I directed the project and used Claude as my assistant for the Python code. The question, the hypothesis, the choice of data and the attributes came from what I know as an athlete and as a marketer. Claude wrote the code following my instructions, and I read each result before deciding the next step. It also helped me put my reading of the results into written English. It made mistakes that I had to catch, and it did not know the sport. The full statement is section 15 of the memo.

## What is here and what is not

```
loved-or-punished/
├── README.md
├── memo/Loved_or_Punished_memo.pdf   The memo, with the one-page summary first
├── notebooks/
│   ├── 00_build_dataset.ipynb        Builds reviews.csv and products.csv from the public files
│   └── 01_analysis.ipynb             Cleaning, distributions, attributes, regression
└── figures/                          The eight charts
```

The review data is not in this repository. It belongs to the Amazon Reviews 2023 data set, and `00_build_dataset.ipynb` rebuilds it from the public files. In the public copy of the notebook and the memo I cleared the two outputs that printed raw review text and reviewer IDs.

To run it again: run `00_build_dataset.ipynb`, upload `reviews.csv` and `products.csv` to a Colab session, open `01_analysis.ipynb` and click "Run all".

[← Back to the portfolio](../README.md)
