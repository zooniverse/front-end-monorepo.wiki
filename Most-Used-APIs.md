# APIs used in Zooniverse's frontend

## Panoptes

### Server-side vs Client-side

https://github.com/zooniverse/front-end-monorepo/pull/3345

## ERAS

ERAS (Enhanced Running Average Stats Service) is Zooniverse's stats service for measuring volunteer effort and contribution. You can find comprehensive technical documentation in the [ERAS Wiki](https://github.com/zooniverse/eras/wiki).

### Common Uses

#### User and Group Stats Pages (lib-user)

The `useStats()` hook in `lib-user` provides a convenient way to fetch user and (user) group classification statistics with automatic caching via SWR (stale-while-revalidate).

**Hypothetical use case**: Suppose you want to fetch the classification statistics for a user, for a specific project, for all time, bucketed by day. You'd make a request like:

```http
GET https://eras.zooniverse.org/classifications/users/12345?project_id=6789&period=day
```

This would return the user with ID 12345's classification stats on project with ID 6789, broken down by days. The `period=day` parameter buckets the response by day, and returns stats for all time. To limit the time range to just 7 days, you'd add `start_date` and `end_date` like:

```http
GET https://eras.zooniverse.org/classifications/users/12345?project_id=6789&period=day&start_date=2023-05-01&end_date=2023-05-08
```

**Using the useStats hook to make the request**:

```javascript
const { data: stats } = useStats({
  endpoint: '/classifications/users',
  sourceId: '12345',
  query: {
    project_id: '6789',
    period: 'day',
    start_date: '2023-05-01',
    end_date: '2023-05-08'
  }
})
```

The hook handles authorization, environment detection (production vs. staging), and caching.

**`sourceId`**: The `sourceId` parameter can be either a **user ID** or a **group ID**—both are valid sources of classification statistics. The hook will only fetch data when `sourceId` is provided.

**Real-world usage** from [UserStatsContainer.jsx](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-user/src/components/UserStats/UserStatsContainer.jsx):

```javascript
import { useStats } from '@hooks'

const STATS_ENDPOINT = '/classifications/users'

// Fetch all projects stats
const { data: allProjectsStats, error: statsError, isLoading: statsLoading } = useStats({
  endpoint: STATS_ENDPOINT,
  sourceId: user?.id,
  query: {
    project_contributions: true,
    time_spent: true
  }
})

// Fetch individual project stats
const { data: projectStats } = useStats({
  endpoint: STATS_ENDPOINT,
  sourceId: user?.id,
  query: {
    project_id: selectedProject.id,
    time_spent: true
  }
})
```

**What `// Fetch all projects stats` returns**:

- Includes `total_count` for the user's classifications across all projects in the requested date range.
- Includes `time_spent` (in seconds) because `time_spent: true` is set.
- Includes `project_contributions` because `project_contributions: true` is set. This is an array showing per-project contribution counts (for example, each item includes a `project_id` and `count`).

Example response shape:

```json
{
  "total_count": 4123,
  "time_spent": 3004,
  "project_contributions": [
    { "project_id": 123, "count": 4000 },
    { "project_id": 234, "count": 123 }
  ]
}
```

**What `// Fetch individual project stats` returns**:

- Includes `total_count` for only the selected project because `project_id` is provided.
- Includes `time_spent` (in seconds) because `time_spent: true` is set.

Example response shape:

```json
{
  "total_count": 250,
  "time_spent": 890
}
```

**Key distinction**: Use `project_contributions: true` when you want per-project breakdowns across *all* projects (returns an array). Use `project_id: <specific_id>` when you want to scope the query to a single project (returns aggregate stats for just that project).

#### Your Stats Section, Classify Page (app-project)

The `useYourProjectStats()` hook in `app-project` provides project-specific classification statistics with two time periods: the last 7 days and all-time. This hook automatically calculates the appropriate date range by fetching the user's account creation date from Panoptes. These stats are used in the "Your Stats" section of the Classify page.

**Example: Comparing recent and all-time project stats**

In [packages/app-project/src/screens/ClassifyPage/components/YourProjectStats/useYourProjectStats.js](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/app-project/src/screens/ClassifyPage/components/YourProjectStats/useYourProjectStats.js):

```javascript
const endpoint = '/classifications/users'

async function fetchStats({ endpoint, projectID, userID, token }) {
  const host = statsHost(env) // Returns production or staging URL
  const headers = { authorization: `Bearer ${token}` }

  // Fetch user creation date to determine date range
  const userCreatedAt = await fetchUserCreatedAt({ token, userID })

  // 7 days stats
  const sevenDaysResponse = await fetch(
    `${host}${endpoint}/${userID}/?period=day&project_id=${projectID}`, 
    { headers }
  )
  const sevenDaysStats = await sevenDaysResponse.json()

  // All-time stats (from user creation date)
  const allTimeResponse = await fetch(
    `${host}${endpoint}/${userID}/?period=week&project_id=${projectID}`, 
    { headers }
  )
  const allTimeStats = await allTimeResponse.json()

  return { sevenDaysStats, allTimeStats }
}
```

**How these stats are displayed**: In [YourProjectStatsContainer.jsx](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/app-project/src/screens/ClassifyPage/components/YourProjectStats/YourProjectStatsContainer.jsx), the container passes the fetched stats to the presentational component:

```javascript
const { data, loading, error } = useYourProjectStats({ projectID, userID })

<YourProjectStats
  data={data}  // Contains sevenDaysStats and allTimeStats
  loading={loading}
  error={error}
/>
```

The presentational component then displays these side by side:

```javascript
<Stat
  label={t('Classify.YourStats.lastSeven')}
  value={data?.sevenDaysStats?.total_count}
/>
<Stat
  label={t('Classify.YourStats.allTime')}
  value={data?.allTimeStats?.total_count}
/>
```

This shows volunteers their classification activity for the current project with a clear comparison of recent activity (last 7 days) and their all time contribution to that project.

## Caesar

## Sugar

## Talk

## Contentful

## Zooniverse Blogs
