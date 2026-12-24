# update-starred-repos

Update the awesome-haxlys README with latest GitHub starred repos and current star counts.

## When to use

- User says "update stars", "sync starred repos", "README 업데이트", "스타 레포 최신화"
- User asks to check for new starred repos
- README header has stale `마지막 업데이트` date

## Workflow

### 1. Fetch all starred repos via GraphQL

```bash
gh api graphql -f query='
query {
  viewer {
    starredRepositories(first: 100, orderBy: {field: STARRED_AT, direction: DESC}) {
      pageInfo { hasNextPage endCursor }
      totalCount
      edges {
        starredAt
        node {
          nameWithOwner
          stargazerCount
          primaryLanguage { name }
          description
        }
      }
    }
  }
}' --jq '
  "total: \(.data.viewer.starredRepositories.totalCount)",
  (.data.viewer.starredRepositories.edges[] |
    "\(.starredAt[0:10]) | \(.node.stargazerCount)⭐ | \(.node.primaryLanguage.name // "-") | \(.node.nameWithOwner)")
'
```

> ⚠️ Use **GraphQL** (`starredAt`). REST `/user/starred` returns `starred_at: null` unless token has `user:star` scope.

If total > 100, paginate with `after` cursor from `pageInfo.endCursor`.

### 2. Find new repos since last update

Check `마지막 업데이트: YYYY-MM-DD` in README header. Filter repos where `starredAt > YYYY-MM-DD` and not already in README.

### 3. Categorize new repos

19 categories, many with sub-categories (see the `###` and `####` headings in README; `## 빠른 탐색` lists only the categories). Match each repo's description/name to the closest category, then to a sub-category if it has any. The table in `.opencode/skills/update-starred-repos/SKILL.md` shows what belongs where; if it disagrees with README, follow README.

### 4. Update star counts for existing repos

```bash
# Current name and star count of every starred repo
gh api graphql --paginate -f query='
query($endCursor: String) {
  viewer {
    starredRepositories(first: 100, after: $endCursor) {
      pageInfo { hasNextPage endCursor }
      nodes { nameWithOwner stargazerCount }
    }
  }
}' --jq '.data.viewer.starredRepositories.nodes[] | "\(.nameWithOwner)|\(.stargazerCount)"' > /tmp/star_counts.txt

# Repos in README but not in the starred list: renamed, moved or unstarred
grep -oE '^- [0-9-]{10} - \[[^]]+' README.md | sed 's/.*\[//' | sort -u > /tmp/repo_names.txt
cut -d'|' -f1 /tmp/star_counts.txt | sort | comm -23 /tmp/repo_names.txt - \
  | xargs -I{} sh -c 'n=$(gh api "repos/$1" --jq .full_name 2>/dev/null) || n="lookup failed"; echo "$1 -> $n"' _ {}
```

If the second command prints a repo with a new name, change its README link to that name first. If the name is unchanged, the repo was unstarred or another repo now uses that address. `lookup failed` means it was deleted or made private. Check both cases by hand.

Then regex-replace `(⭐ [0-9,]+)` with current values.

### 5. Edit README

Entry format (preserve exactly):
```
- YYYY-MM-DD - [owner/repo](https://github.com/owner/repo) (⭐ 123,456) - Language - Korean description
```

Update these:
- **Header**: `마지막 업데이트: YYYY-MM-DD`, total repo count
- **Quick nav**: category counts + anchor links (GitHub generates anchors from header text, e.g. `### Foo (N)` → `#foo-n`)
- **Section headers**: `### Category (N)` and `#### Sub-category (N)`
- **Existing entries**: star counts  
- **New entries**: inserted at section start (date descending)
- **README 상단 기준문구**: `2025년 이후 별표 목록은 {N}개이고`

### 6. Verify

```bash
# Total entry count
grep -c 'github\.com/' README.md
# No duplicates
grep -o 'github\.com/[^)]*' README.md | sort | uniq -d
# Section counts match
grep -E '^#{3,4} ' README.md
```

## Notes

- `gh auth status` required before running API calls
- All descriptions in Korean
- Star count format: comma-separated thousands (e.g. 123,456)
- Language field omitted when null or "Unknown"
- `.opencode/skills/update-starred-repos/` has the OpenCode-specific variant of this same skill
