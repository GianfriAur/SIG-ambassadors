# New PHP repositories on GitHub, year by year

**collected: 2026-12-16. 2026 is a partial year, counted to 15 December**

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
| 2010 | 11,800 | 1,486 | 12.59% | 10,068 | 85.32% | 246 | 2.08% | 6,604 | 55.97% |
| 2011 | 29,498 | 3,323 | 11.27% | 25,568 | 86.68% | 607 | 2.06% | 17,410 | 59.02% |
| 2012 | 58,964 | 5,406 | 9.17% | 52,187 | 88.51% | 1,371 | 2.33% | 37,287 | 63.24% |
| 2013 | 99,724 | 8,213 | 8.24% | 89,584 | 89.83% | 1,927 | 1.93% | 67,883 | 68.07% |
| 2014 | 144,477 | 9,027 | 6.25% | 132,567 | 91.76% | 2,883 | 2.00% | 103,119 | 71.37% |
| 2015 | 218,907 | 26,967 | 12.32% | 187,756 | 85.77% | 4,184 | 1.91% | 167,405 | 76.47% |
| 2016 | 262,434 | 11,467 | 4.37% | 245,908 | 93.70% | 5,059 | 1.93% | 203,960 | 77.72% |
| 2017 | 346,733 | 11,975 | 3.45% | 313,073 | 90.29% | 21,685 | 6.25% | 266,381 | 76.83% |
| 2018 | 373,758 | 11,275 | 3.02% | 355,377 | 95.08% | 7,106 | 1.90% | 309,020 | 82.68% |
| 2019 | 386,440 | 10,960 | 2.84% | 365,655 | 94.62% | 9,824 | 2.54% | 259,771 | 67.22% |
| 2020 | 459,000 | 10,060 | 2.19% | 436,801 | 95.16% | 12,139 | 2.64% | 312,880 | 68.17% |
| 2021 | 523,779 | 7,403 | 1.41% | 504,825 | 96.38% | 11,551 | 2.21% | 453,023 | 86.49% |
| 2022 | 542,618 | 6,142 | 1.13% | 523,203 | 96.42% | 13,273 | 2.45% | 474,057 | 87.36% |
| 2023 | 644,233 | 5,382 | 0.84% | 621,150 | 96.42% | 17,701 | 2.75% | 571,406 | 88.70% |
| 2024 | 779,519 | 6,243 | 0.80% | 740,518 | 95.00% | 32,758 | 4.20% | 699,168 | 89.69% |
| 2025 | 781,957 | 3,938 | 0.50% | 667,147 | 85.32% | 110,872 | 14.18% | 669,938 | 85.67% |
| 2026 (to 15 December) | 925,373 | 2,623 | 0.28% | 331 | 0.04% | 922,419 | 99.68% | n/a | n/a |

The number of new PHP repositories has gone up every year. 2026 passed 2025 with two weeks still to go: 925,373 against 781,957, or 18.3% more.

Between 2008 and 2024 there were 4,886,438 new repositories. Today 94.30% of them are quiet, 2.91% are active and 2.78% are archived.

Archiving is rare, and the older years have more of it: 13.45% for 2008, 0.80% for 2024. 2015 is out of line with the years around it, at 12.32%. In the active column the same is true of 2017, at 6.25%.

Most repositories stop in their first year. Of those created between 2008 and 2024, 3,951,619 had their last push in the year of creation, which is 80.87%. For 2024 they are 699,168 out of 779,519, or 89.69%: these became inactive in 2025 and have had no push since. The share was 40.92% for 2008. 2019 and 2020 are lower than the years around them, at 67.22% and 68.17%.

## Repositories with at least 10 stars

| Created in | New repositories | Archived | Share | Quiet for 12 months | Share | Active | Share | Stopped by the following year | Share |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2008 | 148 | 30 | 20.27% | 111 | 75.00% | 7 | 4.73% | 24 | 16.22% |
| 2009 | 747 | 151 | 20.21% | 537 | 71.89% | 59 | 7.90% | 129 | 17.27% |
| 2010 | 1,842 | 392 | 21.28% | 1,279 | 69.44% | 171 | 9.28% | 329 | 17.86% |
| 2011 | 3,393 | 661 | 19.48% | 2,337 | 68.88% | 395 | 11.64% | 513 | 15.12% |
| 2012 | 4,811 | 936 | 19.46% | 3,231 | 67.16% | 644 | 13.39% | 716 | 14.88% |
| 2013 | 6,088 | 1,046 | 17.18% | 4,129 | 67.82% | 913 | 15.00% | 894 | 14.68% |
| 2014 | 6,521 | 1,058 | 16.22% | 4,389 | 67.31% | 1,074 | 16.47% | 914 | 14.02% |
| 2015 | 7,453 | 1,225 | 16.44% | 4,764 | 63.92% | 1,464 | 19.64% | 1,094 | 14.68% |
| 2016 | 7,502 | 1,138 | 15.17% | 4,872 | 64.94% | 1,492 | 19.89% | 1,188 | 15.84% |
| 2017 | 7,513 | 963 | 12.82% | 4,941 | 65.77% | 1,609 | 21.42% | 1,389 | 18.49% |
| 2018 | 6,506 | 799 | 12.28% | 4,215 | 64.79% | 1,492 | 22.93% | 1,337 | 20.55% |
| 2019 | 5,818 | 661 | 11.36% | 3,536 | 60.78% | 1,621 | 27.86% | 1,056 | 18.15% |
| 2020 | 5,548 | 482 | 8.69% | 3,427 | 61.77% | 1,639 | 29.54% | 1,085 | 19.56% |
| 2021 | 4,000 | 301 | 7.53% | 2,418 | 60.45% | 1,281 | 32.02% | 922 | 23.05% |
| 2022 | 3,518 | 230 | 6.54% | 1,978 | 56.23% | 1,310 | 37.24% | 881 | 25.04% |
| 2023 | 3,309 | 163 | 4.93% | 1,835 | 55.45% | 1,311 | 39.62% | 1,102 | 33.30% |
| 2024 | 2,524 | 98 | 3.88% | 1,207 | 47.82% | 1,219 | 48.30% | 795 | 31.50% |
| 2025 | 2,268 | 77 | 3.40% | 792 | 34.92% | 1,399 | 61.68% | 828 | 36.51% |
| 2026 (to 15 December) | 1,834 | 26 | 1.42% | 0 | 0.00% | 1,808 | 98.58% | n/a | n/a |

These are 81,343 repositories, 1.23% of the total.

They last longer. For the years 2008 to 2024, 22.92% are still active, against 2.91% of all repositories. They are also archived more often: 13.38% against 2.78%.

The active share goes up with every year of creation, from 4.73% for 2008 to 48.30% for 2024. For repositories created in 2020 it is 29.54%.

Far fewer of them stop early: 18.60% of those created between 2008 and 2024 had their last push in the year of creation, against 80.87% of all repositories. For 2024 it is 31.50%.

The number of new repositories in this table peaks in 2017 at 7,513 and goes down afterwards, while the total keeps growing. Part of the fall is due to time, because a repository from 2025 has had one year to collect 10 stars and one from 2017 has had nine. This data cannot say how large that part is.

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
