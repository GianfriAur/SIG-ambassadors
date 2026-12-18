# GitHub repositories by year of creation and language

**Source:** [GitHub REST API](../sources.md#15-github-rest-api). [Open the search endpoint documentation](https://docs.github.com/en/rest/search/search#search-repositories).

**data freshness: live, the API answers from current state**

The counts of [GitHub PHP repositories by year of creation](github-php-new-repositories.md), taken for PHP, Python, JavaScript, TypeScript, Ruby, Java, C#, Go, Rust and Kotlin with the same queries and the same dates.

### Definitions

They are the ones of the PHP extraction, with the language as a parameter.

| Group | Rule | Search qualifiers |
|---|---|---|
| New | created in the year, forks excluded | `language:"X" created:YYYY-01-01..YYYY-12-31`, ending at 2026-12-15 for 2026 |
| Archived | marked read-only by its owner, counted as abandoned | the above plus `archived:true` |
| Quiet | not archived, last push before 2025-12-15 | the above plus `archived:false pushed:<2025-12-15` |
| Active | not archived, pushed on or after 2025-12-15 | the above plus `archived:false pushed:>=2025-12-15` |
| Stopped by the following year | archived or not, last push in the year of creation | the first row plus `pushed:<YYYY+1-01-01`, and `pushed:<2025-12-15` for 2025 |

Archived, quiet and active add up to new. Stopped by the following year overlaps them.

Node is not a language for GitHub. Its projects are counted under JavaScript or TypeScript, together with code written for the browser.

### Method

Only `total_count` is read. Each language needs 188 counts: five for each year, four for 2026, once for every repository and once for those with at least 10 stars today.

Some searches over a whole year are too heavy for the API. It answers with a partial count and sets `incomplete_results`, and asking again gives the same answer until the rate limit is reached. When that happens twice the script splits the range of creation dates in two halves and adds the two counts. The halves share no day. This was needed for 2026 in Python, JavaScript, TypeScript, Java and C#.

### Collector

`count_languages.php`, run with `php count_languages.php`. It makes about 1,900 requests and takes between five and six hours without a token. A number of minutes can be given as argument, and the script stops at the end of the year it is working on. Finished years are kept in the output file, so the next run resumes from there.

```php
<?php
declare(strict_types=1);

/**
 * Counts the repositories of each language created on GitHub in each year, by their state today.
 *
 * Only total_count is read, so the 1,000 result cap on a search does not apply.
 * The four counts of a year are separate queries on purpose: archived, quiet and
 * active have to add up to created, and the script reports by how much they miss.
 *
 * stopped is a fifth count that overlaps the others: last push in the year of
 * creation, so the twelve months without a push run out in the following year.
 */

const LANGUAGES   = ['PHP', 'Python', 'JavaScript', 'TypeScript', 'Ruby', 'Java', 'C#', 'Go', 'Rust', 'Kotlin'];
const FIRST_YEAR  = 2008;
const LAST_YEAR   = 2026;
const LAST_DAY    = '2026-12-15';   // same end date as the PHP collection
const CUTOFF      = '2025-12-15';   // twelve months before the collection
const POPULATIONS = ['all' => '', 'stars10' => ' stars:>=10'];
const OUTPUT      = 'languages_by_year.json';
const THROTTLE    = 9;              // anonymous callers get 10 search requests a minute
const MAX_RETRIES = 8;

/** Returns null when the search keeps running out of time. */
function countMatches(string $query): ?int
{
    $url = 'https://api.github.com/search/repositories?'
         . http_build_query(['q' => $query, 'per_page' => 1]);
    $context = stream_context_create(['http' => [
        'header'        => "Accept: application/vnd.github+json\r\n"
                         . "User-Agent: php-research\r\n",
        'timeout'       => 60,
        'ignore_errors' => true,
    ]]);

    $incomplete = 0;
    for ($attempt = 1; $attempt <= MAX_RETRIES; $attempt++) {
        sleep(THROTTLE);
        $http_response_header = null;
        $body   = @file_get_contents($url, false, $context);
        $result = $body === false ? null : json_decode($body, true);

        // A search that times out answers with a partial count and says so.
        if (isset($result['total_count']) && $result['incomplete_results'] === false) {
            return $result['total_count'];
        }
        $status = $http_response_header[0] ?? 'no answer';
        fwrite(STDERR, sprintf("  attempt %d: %s, %s\n", $attempt, $status,
            $result['message'] ?? (isset($result['total_count']) ? 'incomplete' : 'no count')));
        // A partial count or a server error means the search is too heavy. Asking
        // again only runs into the rate limit. A network failure has no status.
        $heavy = isset($result['total_count']) || preg_match('/ 5\d\d/', $status);
        if ($heavy && ++$incomplete === 2) {
            return null;
        }
        // The secondary limit asks for a few minutes of silence, so wait longer each time.
        $limited = str_contains($result['message'] ?? '', 'rate limit');
        sleep($limited ? 180 * $attempt : 20);
    }

    fwrite(STDERR, "gave up on {$query}\n");
    exit(1);
}

/**
 * Counts over a range of creation dates. A search too heavy to complete is split
 * into two halves: the halves share no day, so their counts add up to the whole.
 */
function countCreated(string $language, string $from, string $to, string $rest): int
{
    $count = countMatches("language:\"{$language}\" created:{$from}..{$to}{$rest}");
    if ($count !== null) {
        return $count;
    }
    if ($from === $to) {
        fwrite(STDERR, "gave up on {$language} {$from}{$rest}\n");
        exit(1);
    }

    $start  = new DateTimeImmutable($from);
    $half   = intdiv($start->diff(new DateTimeImmutable($to))->days, 2);
    $middle = $start->modify("+{$half} days");
    fwrite(STDERR, "  split {$language} {$from}..{$to}{$rest}\n");

    return countCreated($language, $from, $middle->format('Y-m-d'), $rest)
         + countCreated($language, $middle->modify('+1 day')->format('Y-m-d'), $to, $rest);
}

// Optional limit in minutes. The run stops between two years, never inside one.
$deadline = isset($argv[1]) ? time() + 60 * (int) $argv[1] : PHP_INT_MAX;

// Finished rows are kept, so an interrupted run resumes where it stopped.
$rows = is_readable(OUTPUT) ? json_decode(file_get_contents(OUTPUT), true) : [];

foreach (LANGUAGES as $language) {
foreach (POPULATIONS as $population => $filter) {
    for ($year = FIRST_YEAR; $year <= LAST_YEAR; $year++) {
        if (isset($rows[$language][$population][$year])) {
            continue;
        }
        if (time() >= $deadline) {
            fwrite(STDERR, "paused before {$language} {$population} {$year}\n");
            exit(0);
        }
        $count = static fn (string $state): int => countCreated(
            $language, "{$year}-01-01", min("{$year}-12-31", LAST_DAY), $filter . $state);
        $row  = [
            'created'  => $count(''),
            'archived' => $count(' archived:true'),
            'quiet'    => $count(' archived:false pushed:<' . CUTOFF),
            'active'   => $count(' archived:false pushed:>=' . CUTOFF),
        ];
        if ($year < LAST_YEAR) {
            // The last push has to be twelve months old, also for the latest year.
            $before = min(($year + 1) . '-01-01', CUTOFF);
            $row['stopped'] = $count(" pushed:<{$before}");
        }
        $row['gap'] = $row['created'] - $row['archived'] - $row['quiet'] - $row['active'];

        $rows[$language][$population][$year] = $row;
        file_put_contents(OUTPUT, json_encode($rows, JSON_PRETTY_PRINT));
        fwrite(STDERR, "{$language} {$population} {$year} " . json_encode($row) . "\n");
    }
}
}
fwrite(STDERR, "complete\n");
```

## Results

**collected: 2026-12-16 and 2026-12-17**

The collection holds 380 rows: ten languages, nineteen years, two populations. The three groups add up to the total in 370 of them. The largest difference is 16, for Python in 2026, on 13,453,686 repositories.

The figures are in [New repositories on GitHub, PHP and other languages](../../reports/repositories-by-year-languages.md).

Back to the [source list](../sources.md), the [list of extractions](../sources.md#2-extractions) or the [reports index](../../reports/README.md).
