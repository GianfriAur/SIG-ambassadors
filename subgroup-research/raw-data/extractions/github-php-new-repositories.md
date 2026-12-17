# GitHub PHP repositories by year of creation

**Source:** [GitHub REST API](../sources.md#15-github-rest-api). [Open the search endpoint documentation](https://docs.github.com/en/rest/search/search#search-repositories).

**data freshness: live, the API answers from current state**

Counts the PHP repositories created on GitHub in each calendar year since 2008, and splits each year by the state its repositories are in today: archived, quiet for twelve months, or active.

Each repository has one creation date, so it is counted in one year only. The state is the one on the day of collection. This says what became of the repositories created in 2015, and does not say how many repositories were archived during 2015.

### Definitions

| Group | Rule | Search qualifiers |
|---|---|---|
| New | created in the year, forks excluded | `language:PHP created:YYYY-01-01..YYYY-12-31`, ending at 2026-12-15 for 2026 |
| Archived | marked read-only by its owner, counted as abandoned | the above plus `archived:true` |
| Quiet | not archived, last push before 2025-12-15 | the above plus `archived:false pushed:<2025-12-15` |
| Active | not archived, pushed on or after 2025-12-15 | the above plus `archived:false pushed:>=2025-12-15` |
| Stopped by the following year | archived or not, last push in the year of creation | the first row plus `pushed:<YYYY+1-01-01`, and `pushed:<2025-12-15` for 2025 |

The search leaves forks out unless `fork:true` is added, so no qualifier is needed for that.

Repositories are counted up to 2026-12-15, the last full day before the collection, and the cutoff is twelve months before that. To run this again on another day, move `LAST_DAY` and `CUTOFF` together.

### Method

Only `total_count` is read from each response. The cap of 1,000 results applies to the repositories a search returns and not to the count, so no windows are needed here.

Stopped by the following year overlaps the other groups. A repository whose last push was in 2024 runs out of its twelve months during 2025, so for the repositories created in 2024 this counts the ones that became inactive in 2025 and have not been pushed to since. For 2025 the cutoff is used in place of the end of the year, so that every repository counted has already completed its twelve months. There is no value for 2026.

The search does not return the date a repository was archived, so this count cannot say in which year that happened.

New, archived, quiet and active are four separate queries. Active could be obtained by subtraction, but counting it gives a check: archived, quiet and active have to add up to new. The script stores the difference in `gap`.

A search that runs out of time answers with a partial count and sets `incomplete_results`. The script discards those answers and asks again.

The same counts are taken twice, once for every repository and once for those with at least 10 stars today.

> [!warning]
> `pushed_at` is the last push to any branch, and not the date of the last commit. It can also be earlier than `created_at`.

### Collector

`count.php`, run with `php count.php`. It makes 188 requests and takes about 25 minutes without a token. Finished years are kept in the output file, so an interrupted run resumes where it stopped.

```php
<?php
declare(strict_types=1);

/**
 * Counts the PHP repositories created on GitHub in each year, by their state today.
 *
 * Only total_count is read, so the 1,000 result cap on a search does not apply.
 * The four counts of a year are separate queries on purpose: archived, quiet and
 * active have to add up to created, and the script reports by how much they miss.
 *
 * stopped is a fifth count that overlaps the others: last push in the year of
 * creation, so the twelve months without a push run out in the following year.
 */

const FIRST_YEAR  = 2008;
const LAST_YEAR   = 2026;
const LAST_DAY    = '2026-12-15';   // the last full day before the collection
const CUTOFF      = '2025-12-15';   // twelve months before the collection
const POPULATIONS = ['all' => '', 'stars10' => ' stars:>=10'];
const OUTPUT      = 'php_by_year.json';
const THROTTLE    = 7;              // anonymous callers get 10 search requests a minute
const MAX_RETRIES = 8;

function countMatches(string $query): int
{
    $url = 'https://api.github.com/search/repositories?'
         . http_build_query(['q' => $query, 'per_page' => 1]);
    $context = stream_context_create(['http' => [
        'header'        => "Accept: application/vnd.github+json\r\n"
                         . "User-Agent: php-research\r\n",
        'timeout'       => 60,
        'ignore_errors' => true,
    ]]);

    for ($attempt = 1; $attempt <= MAX_RETRIES; $attempt++) {
        sleep(THROTTLE);
        $body   = @file_get_contents($url, false, $context);
        $result = $body === false ? null : json_decode($body, true);

        // A search that times out answers with a partial count and says so.
        if (isset($result['total_count']) && $result['incomplete_results'] === false) {
            return $result['total_count'];
        }
        fwrite(STDERR, sprintf("  attempt %d: %s\n", $attempt,
            $result['message'] ?? 'incomplete or failed'));
        sleep(20);
    }

    fwrite(STDERR, "gave up on {$query}\n");
    exit(1);
}

// Finished rows are kept, so an interrupted run resumes where it stopped.
$rows = is_readable(OUTPUT) ? json_decode(file_get_contents(OUTPUT), true) : [];

foreach (POPULATIONS as $population => $filter) {
    for ($year = FIRST_YEAR; $year <= LAST_YEAR; $year++) {
        if (isset($rows[$population][$year])) {
            continue;
        }
        $base = "language:PHP created:{$year}-01-01.." . min("{$year}-12-31", LAST_DAY) . $filter;
        $row  = [
            'created'  => countMatches($base),
            'archived' => countMatches("{$base} archived:true"),
            'quiet'    => countMatches("{$base} archived:false pushed:<" . CUTOFF),
            'active'   => countMatches("{$base} archived:false pushed:>=" . CUTOFF),
        ];
        if ($year < LAST_YEAR) {
            // The last push has to be twelve months old, also for the latest year.
            $before = min(($year + 1) . '-01-01', CUTOFF);
            $row['stopped'] = countMatches("{$base} pushed:<{$before}");
        }
        $row['gap'] = $row['created'] - $row['archived'] - $row['quiet'] - $row['active'];

        $rows[$population][$year] = $row;
        file_put_contents(OUTPUT, json_encode($rows, JSON_PRETTY_PRINT));
        fwrite(STDERR, "{$population} {$year} " . json_encode($row) . "\n");
    }
}
```

## Results

**collected: 2026-12-16**

6,593,768 repositories, of which 81,343 have at least 10 stars. The three groups add up to the total in 37 of the 38 rows. The other one is 2019 in the count of every repository, off by 1. The data is live and the queries of a year run several seconds apart.

The figures are in [New PHP repositories on GitHub, year by year](../../reports/php-repositories-by-year.md).

Back to the [source list](../sources.md), the [list of extractions](../sources.md#2-extractions) or the [reports index](../../reports/README.md).
