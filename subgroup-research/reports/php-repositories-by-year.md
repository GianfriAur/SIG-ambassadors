# New PHP repositories on GitHub, year by year

**collected: 2026-12-15, last column on 2026-12-16. 2026 is a partial year**

**Question:** how many PHP repositories are created on GitHub each year, how many of them have been abandoned, and how many have gone twelve months without a push?

**Extractions:** [GitHub PHP repositories by year of creation](../raw-data/extractions/github-php-new-repositories.md)

## How to read the tables

Each row holds only the repositories created in that year, forks excluded. The other columns say what state those same repositories are in today:

* **Archived**: the owner marked the repository as read-only. This is what the report counts as abandoned.
* **Quiet for 12 months**: not archived, and the last push was before 15 December 2025.
* **Active**: not archived, with at least one push since 15 December 2025.
* **Stopped by the following year**: the last push was in the year of creation, so the twelve months without a push ran out in the year after. For the repositories created in 2024, these are the ones that became inactive during 2025. Archived repositories are included.

The first three groups add up to the total. The last one overlaps them and should not be added.

The 2015 row therefore describes the repositories born in 2015. It does not say how many were archived during 2015.

## Every PHP repository

| Created in | New repositories | Archived | Share | Quiet for 12 months | Share | Active | Share | Stopped by the following year | Share |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2008 | 699 | 94 | 13.45% | 593 | 84.84% | 12 | 1.72% | 286 | 40.92% |
| 2009 | 3,855 | 536 | 13.90% | 3,239 | 84.02% | 80 | 2.08% | 1,959 | 50.82% |
| 2010 | 11,800 | 1,485 | 12.58% | 10,070 | 85.34% | 245 | 2.08% | 6,604 | 55.97% |
| 2011 | 29,498 | 3,322 | 11.26% | 25,570 | 86.68% | 606 | 2.05% | 17,410 | 59.02% |
| 2012 | 58,968 | 5,400 | 9.16% | 52,198 | 88.52% | 1,370 | 2.32% | 37,288 | 63.23% |
| 2013 | 99,735 | 8,203 | 8.22% | 89,608 | 89.85% | 1,924 | 1.93% | 67,883 | 68.06% |
| 2014 | 144,492 | 9,026 | 6.25% | 132,585 | 91.76% | 2,881 | 1.99% | 103,121 | 71.37% |
| 2015 | 218,927 | 26,959 | 12.31% | 187,791 | 85.78% | 4,177 | 1.91% | 167,413 | 76.47% |
| 2016 | 262,459 | 11,462 | 4.37% | 245,947 | 93.71% | 5,050 | 1.92% | 203,964 | 77.71% |
| 2017 | 346,762 | 11,966 | 3.45% | 313,123 | 90.30% | 21,673 | 6.25% | 266,390 | 76.82% |
| 2018 | 373,801 | 11,257 | 3.01% | 355,449 | 95.09% | 7,095 | 1.90% | 309,033 | 82.67% |
| 2019 | 386,488 | 10,944 | 2.83% | 365,729 | 94.63% | 9,815 | 2.54% | 259,779 | 67.22% |
| 2020 | 459,119 | 10,026 | 2.18% | 436,955 | 95.17% | 12,138 | 2.64% | 312,902 | 68.15% |
| 2021 | 523,861 | 7,395 | 1.41% | 504,920 | 96.38% | 11,546 | 2.20% | 453,053 | 86.48% |
| 2022 | 542,677 | 6,133 | 1.13% | 523,274 | 96.42% | 13,270 | 2.45% | 474,072 | 87.36% |
| 2023 | 644,316 | 5,372 | 0.83% | 621,278 | 96.42% | 17,667 | 2.74% | 571,420 | 88.69% |
| 2024 | 779,648 | 6,236 | 0.80% | 740,677 | 95.00% | 32,735 | 4.20% | 699,189 | 89.68% |
| 2025 | 782,129 | 3,927 | 0.50% | 667,335 | 85.32% | 110,867 | 14.18% | 669,996 | 85.66% |
| 2026 (to 15 December) | 924,425 | 2,641 | 0.29% | 331 | 0.04% | 921,457 | 99.68% | n/a | n/a |

The number of new PHP repositories has gone up every year. 2026 passed 2025 with two weeks still to go: 924,425 against 782,129, or 18.2% more.

Between 2008 and 2024 there were 4,887,105 new repositories. Today 94.31% of them are quiet, 2.91% are active and 2.78% are archived.

Archiving is rare, and the older years have more of it: 13.45% for 2008, 0.80% for 2024. 2015 is out of line with the years around it, at 12.31%. In the active column the same is true of 2017, at 6.25%.

Most repositories stop in their first year. Of those created between 2008 and 2024, 3,951,766 had their last push in the year of creation, which is 80.86%. For 2024 they are 699,189 out of 779,648, or 89.68%: these became inactive in 2025 and have had no push since. The share was 40.92% for 2008. 2019 and 2020 are lower than the years around them, at 67.22% and 68.15%.

## Repositories with at least 10 stars

| Created in | New repositories | Archived | Share | Quiet for 12 months | Share | Active | Share | Stopped by the following year | Share |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2008 | 148 | 30 | 20.27% | 111 | 75.00% | 7 | 4.73% | 24 | 16.22% |
| 2009 | 747 | 151 | 20.21% | 537 | 71.89% | 59 | 7.90% | 129 | 17.27% |
| 2010 | 1,842 | 391 | 21.23% | 1,281 | 69.54% | 170 | 9.23% | 329 | 17.86% |
| 2011 | 3,393 | 661 | 19.48% | 2,338 | 68.91% | 394 | 11.61% | 513 | 15.12% |
| 2012 | 4,811 | 936 | 19.46% | 3,232 | 67.18% | 643 | 13.37% | 716 | 14.88% |
| 2013 | 6,088 | 1,043 | 17.13% | 4,133 | 67.89% | 912 | 14.98% | 894 | 14.68% |
| 2014 | 6,521 | 1,058 | 16.22% | 4,391 | 67.34% | 1,072 | 16.44% | 914 | 14.02% |
| 2015 | 7,453 | 1,221 | 16.38% | 4,771 | 64.01% | 1,461 | 19.60% | 1,094 | 14.68% |
| 2016 | 7,502 | 1,138 | 15.17% | 4,874 | 64.97% | 1,490 | 19.86% | 1,188 | 15.84% |
| 2017 | 7,514 | 961 | 12.79% | 4,948 | 65.85% | 1,605 | 21.36% | 1,389 | 18.49% |
| 2018 | 6,508 | 797 | 12.25% | 4,223 | 64.89% | 1,488 | 22.86% | 1,337 | 20.54% |
| 2019 | 5,818 | 659 | 11.33% | 3,540 | 60.85% | 1,619 | 27.83% | 1,056 | 18.15% |
| 2020 | 5,548 | 477 | 8.60% | 3,434 | 61.90% | 1,637 | 29.51% | 1,085 | 19.56% |
| 2021 | 4,001 | 301 | 7.52% | 2,420 | 60.48% | 1,280 | 31.99% | 922 | 23.04% |
| 2022 | 3,517 | 230 | 6.54% | 1,977 | 56.21% | 1,310 | 37.25% | 881 | 25.05% |
| 2023 | 3,308 | 163 | 4.93% | 1,837 | 55.53% | 1,308 | 39.54% | 1,103 | 33.34% |
| 2024 | 2,523 | 98 | 3.88% | 1,206 | 47.80% | 1,219 | 48.32% | 795 | 31.51% |
| 2025 | 2,267 | 76 | 3.35% | 792 | 34.94% | 1,399 | 61.71% | 828 | 36.52% |
| 2026 (to 15 December) | 1,743 | 26 | 1.49% | 0 | 0.00% | 1,717 | 98.51% | n/a | n/a |

These are 81,252 repositories, 1.23% of the total.

They last longer. For the years 2008 to 2024, 22.88% are still active, against 2.91% of all repositories. They are also archived more often: 13.35% against 2.78%.

The active share goes up with every year of creation, from 4.73% for 2008 to 48.32% for 2024. For repositories created in 2020 it is 29.51%.

Far fewer of them stop early: 18.60% of those created between 2008 and 2024 had their last push in the year of creation, against 80.86% of all repositories. For 2024 it is 31.51%.

The number of new repositories in this table peaks in 2017 at 7,514 and goes down afterwards, while the total keeps growing. Part of the fall is due to time, because a repository from 2025 has had one year to collect 10 stars and one from 2017 has had nine. This data cannot say how large that part is.

## What is wrong with these numbers

Archived is a lower bound for abandoned. Archiving is a voluntary step, and an owner who walks away from a project usually does not take it. Many of the quiet repositories are abandoned too, and nothing in this data tells them apart from the ones that are finished and need no changes.

The years do not have the same age. A repository from 2012 has had fourteen years to go quiet and one from 2025 has had one, so the last rows look healthier for that reason alone. 2025 and 2026 should not be compared with the earlier years on the state columns.

2026 has almost no quiet repositories because none of them is twelve months old. The 331 that appear have a last push dated before their own creation on GitHub.

Stopped by the following year leaves out the repositories that went quiet for a year and were picked up again later, because only the latest push is known. It also says nothing about when an archived repository was archived. A repository created in December has had less time to receive a second push than one created in January, and both count the same. For 2025 the last push has to be before 15 December 2025, so that row is slightly low.

Deleted and private repositories are not visible. The count of new repositories is the count of those that still exist and are public, so it is lower than the number created at the time, and older years have had longer to lose some.

The creation date is the one on GitHub. A project started elsewhere and moved to GitHub later is counted in the year it moved.

A push is not a commit. The date used is the last push to any branch.

The language is the one GitHub assigns today, based on which language has the most bytes. A PHP project with a large JavaScript front end can be missing from these tables.

Stars are counted today. The second table holds the repositories that have 10 stars now, whenever they got them.

Back to the [reports index](README.md) or the [source list](../raw-data/sources.md).
