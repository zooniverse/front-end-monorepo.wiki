* This is an outline to be updated *

# APIs used in Zooniverse's frontend

## Panoptes

### Server-side vs Client-side

https://github.com/zooniverse/front-end-monorepo/pull/3345

## ERAS

ERAS (Enhanced Running Average Stats Service) is Zooniverse's stats service for measuring volunteer effort and contribution. You can find comprehensive technical documentation in the [ERAS Wiki](https://github.com/zooniverse/eras/wiki).

### What ERAS Does

ERAS provides statistics for comments and classifications. Classifications are grouped by user or (user) group. Comments and classifications can be bucketed by day, week, month, or year, and can be scoped to a project or workflow. Requests can be made for a specific date range or for all time.

### How FEM Uses ERAS

Some of the components that use ERAS stats include, but are not limited to:

* [Zooniverse about page](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-content/src/components/Stats/Stats.jsx) 
* [User home page](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-user/src/components/UserHome/components/Dashboard/components/StatsTabs/StatsTabsContainer.jsx)
* [User stats page](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-user/src/components/UserStats/UserStatsContainer.jsx)
* [Group stats page](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-user/src/components/GroupStats/GroupStats.jsx)
* [Classify page, Your Stats section](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/app-project/src/screens/ClassifyPage/components/YourProjectStats/YourProjectStatsContainer.jsx)

### Basic ERAS GET Examples

For project-scoped user classifications, bucketed by day:

```http
GET https://eras.zooniverse.org/classifications/users/12345?project_id=6789&period=day
```

For a bounded 7-day window:

```http
GET https://eras.zooniverse.org/classifications/users/12345?project_id=6789&period=day&start_date=2023-05-01&end_date=2023-05-08
```

### ERAS Hook Example

The same request shape through a [stats hook](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-user/src/hooks/useStats.js):

```javascript
const { data: stats, error, isLoading } = useStats({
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

The hook determines the proper ERAS host (production or staging), provides client-side authorization, loading/error state, and response caching.

### ERAS Response

See the [ERAS Wiki for detailed request and response documentation](https://github.com/zooniverse/eras/wiki/API-Callout-Examples), including field definitions and example responses.

### UTC

In accordance with [ADR 61](https://github.com/zooniverse/front-end-monorepo/blob/main/docs/arch/adr-61.md), FEM shows ERAS stats in UTC.

## Caesar

Caesar is Zooniverse's aggregation service. FEM fetches reductions via GraphQL and renders them as consensus lines (transcription) or pre-populated marks (drawing).

For background on *why* this works the way it does, see [ADR 60](https://github.com/zooniverse/front-end-monorepo/blob/main/docs/arch/adr-60.md). For hook API docs, see the [Hooks README](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/hooks/Readme.md). For test projects, see [Benchmark Projects](https://github.com/zooniverse/front-end-monorepo/wiki/Benchmark-Projects).

### Data Flow

```
Workflow.caesarReducer → 'alice' | 'machineLearnt' | ''
       ↓
useCaesarReductions(key) → GraphQL fetch → Subject.setCaesarReductions()
       ↓                                          ↓
useTranscriptionReductions()          useMachineLearntReductions()
       ↓                                          ↓
TranscribedLines.jsx                  DrawingToolMarksConnector.jsx
```

| Step | File | What to check |
|------|------|---------------|
| Reducer key | [`Workflow.js` L53-61](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/WorkflowStore/Workflow/Workflow.js#L53-L61) | Transcription: task `type === 'transcription'` → `'alice'`. Drawing: `enable_caesar_data_fetching === true` + [compatible tool type](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/WorkflowStore/Workflow/Workflow.js#L103) → `'machineLearnt'`. Empty string → no fetch. |
| Config flag | [`WorkflowConfiguration.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/WorkflowStore/Workflow/WorkflowConfiguration/WorkflowConfiguration.js) | `enable_caesar_data_fetching` (default `false`). Set via PFE project builder behind `caesarDataFetching` experimental flag. |
| GraphQL fetch | [`useCaesarReductions.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/hooks/useCaesarReductions.js) | Fires on subject change. Errors go to Sentry + console. |
| Client | [`ClassifierContainer.jsx` L25-34](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/components/Classifier/ClassifierContainer.jsx#L25-L34) | Prod: `caesar.zooniverse.org/graphql`. Other: `caesar-staging.zooniverse.org/graphql`. |
| Storage | [`Subject.js` L10, L25](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/subjects/Subject/Subject.js#L10) | `CaesarReductions` union type discriminated by `reducer` literal. `caesarReductionsLoadedForStep` prevents duplicate mark creation. |
| Transcription | [`TranscriptionReductions.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/subjects/Subject/TranscriptionReductions/TranscriptionReductions.js) → [`useTranscriptionReductions.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/hooks/useTranscriptionReductions.js) → [`TranscribedLines.jsx`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/components/Classifier/components/SubjectViewer/components/InteractionLayer/components/TranscribedLines/TranscribedLines.jsx) | `consensusLines(frame)` → SVG overlays. Visibility gated by `shownMarks === ALL` and `lines.length > 0`. |
| Drawing | [`MachineLearntReductions.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/subjects/Subject/MachineLearntReductions/MachineLearntReductions.js) → [`useMachineLearntReductions.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/hooks/useMachineLearntReductions.js) → [`DrawingToolMarksConnector.jsx`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/components/Classifier/components/SubjectViewer/components/InteractionLayer/components/DrawingToolMarks/DrawingToolMarksConnector.jsx) | `findCurrentTaskMarks({ stepKey })` → `tool.createMark()`. Mark shape must match [`reducedSubjectMocks.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/subjects/Subject/MachineLearntReductions/reducedSubjectMocks.js). |

### Debugging

**No data loading?** Walk the chain:
1. `classifierStore.workflows.active.caesarReducer` — empty string means Caesar won't fetch. Check task type and config flag.
2. Network tab → `caesar.zooniverse.org/graphql` — no request means `subject?.id` or `reducerKey` is falsy.
3. Response empty → Caesar-side issue (extractors/reducers not configured). Test directly: `curl -X POST https://caesar.zooniverse.org/graphql -H 'Content-Type: application/json' -d '{"query":"{ workflow(id: ID) { subject_reductions(subjectId: ID, reducerKey: \"KEY\") { data } } }"}'`
4. `classifierStore.subjects.active.caesarReductions` null → race condition (subject changed before fetch resolved).

**Data loading but marks wrong?** Compare against [`reducedSubjectMocks.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/subjects/Subject/MachineLearntReductions/reducedSubjectMocks.js) for expected field shapes.

### Adding a New Drawing Tool Type

1. Add tool type string to the `toolTypes` array in [`Workflow.js` L103](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/WorkflowStore/Workflow/Workflow.js#L103)
2. Add mock to [`reducedSubjectMocks.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/subjects/Subject/MachineLearntReductions/reducedSubjectMocks.js)
3. Verify the tool's MST model accepts the fields Caesar outputs (may need field name mapping in the hook)
4. Add test case to [`MachineLearntReductions.spec.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/subjects/Subject/MachineLearntReductions/MachineLearntReductions.spec.js)

### Adding a New Task Type

Currently only two paths exist (transcription + drawing). Mixed reducer types in one workflow are [not supported](https://github.com/zooniverse/front-end-monorepo/blob/main/docs/arch/adr-60.md). To add a third:

1. New MST model with `reducer: types.literal('key')` → add to union in [`Subject.js` L10](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/subjects/Subject/Subject.js#L10)
2. New condition in [`Workflow.js` :: `caesarReducer`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-classifier/src/store/WorkflowStore/Workflow/Workflow.js#L53-L61)
3. New wrapper hook consuming `useCaesarReductions(key)` → wire into component

## Sugar

Sugar is Zooniverse's notification service. It pushes server-sent events to the browser over a
websocket, falling back to long polling. Talk notifications, project announcements and
intervention experiments all arrive this way.

The server is [zooniverse/sugar](https://github.com/zooniverse/sugar), a wrapper around Redis
pub/sub. The client ships inside panoptes-client as
[`lib/SugarClient`](https://github.com/zooniverse/panoptes-javascript-client/tree/main/lib/SugarClient),
wired up by [`lib/sugar.js`](https://github.com/zooniverse/panoptes-javascript-client/blob/main/lib/sugar.js).
The standalone [Sugar-Client](https://github.com/zooniverse/Sugar-Client) repo is archived and
cannot connect to the current server; ignore it.

Full API reference, generated from the client source and verified by its test suite:
[`docs/sugar.md`](https://github.com/zooniverse/panoptes-javascript-client/blob/main/docs/sugar.md)
([PR #293](https://github.com/zooniverse/panoptes-javascript-client/pull/293)).

### Data Flow

```
Panoptes auth change → sugarClient.refreshToken() → socket opens
       ↓
sugarClient.subscribeTo('user:1755' | 'project-1755' | 'zooniverse')
       ↓
server publishes → { channel, type, data }
       ↓
sugarClient.on('notification' | 'announcement' | 'experiment')
```

Nothing calls `connect()` directly. The socket is created with `manual: true` and only opens
when Panoptes auth hands the client a token, so a logged-out visitor never connects.

### Where It Is Used

| App | Channel | What it does | File |
|-----|---------|--------------|------|
| FEM | `user:<id>` | Talk notification and message counts in ZooHeader | [`Notifications.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/app-project/stores/User/UserPersonalization/Notifications/Notifications.js) |
| FEM | `project-<id>` | Counts the visitor in project presence | [`useSugarProject.js`](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/app-project/src/hooks/useSugarProject.js) |
| PFE | `project-<id>` | Intervention experiments | [`interventions.js`](https://github.com/zooniverse/Panoptes-Front-End/blob/main/app/redux/ducks/interventions.js), [`init-store.js`](https://github.com/zooniverse/Panoptes-Front-End/blob/main/app/redux/init-store.js) |
| PFE | section, default `zooniverse` | Talk presence | [`talk/index.cjsx`](https://github.com/zooniverse/Panoptes-Front-End/blob/main/app/talk/index.cjsx) |
| PFE | HTTP only | Active user list and count | [`active-users.jsx`](https://github.com/zooniverse/Panoptes-Front-End/blob/main/app/talk/active-users.jsx), [`talk-status.jsx`](https://github.com/zooniverse/Panoptes-Front-End/blob/main/app/pages/project/home/talk-status.jsx) |

Private channels are colon separated (`user:1755`), public ones hyphenated (`project-1755`).
`project:1755` is not a project channel.

### Worth Knowing

* `unsubscribeFrom` leaves `on` listeners registered. Only `off` removes them, so a routine that
  subscribes and registers together and later only unsubscribes will handle every message twice.
* Subscribing to a channel you are not allowed to join is a silent no-op. No frame, no error, and
  `subscribeTo` still returns `true`.
* `lib/sugar.js` only exports in a browser, so SSR code has to import it dynamically and guard
  until it resolves.

## Talk

Talk is Zooniverse's message-board space. Each project has its own Talk boards that act as a forum for volunteers to interact with one another as well as the research team. You can find the API source code at the [Talk API repository](https://github.com/zooniverse/talk-api).

### Resource Hierarchy

Talk organizes content in the following hierarchy:

| Level | Description | Examples |
| ----- | ----------- | -------- |
| **Board** | A top-level container for discussions around a specific topic | Notes (on subjects), Help, or Chat |
| **Discussion** | A parent of comments, grouping related conversation threads within a board | Subject 987, Issue with Workflow, or Favorite Planet |
| **Comment** | An individual message or response within a discussion | "Is it an alien?", "I can't draw on the image", or "Jupiter is the best!" |

### Basic Talk GET Examples

For retrieving all discussions in a board:

```http
GET https://talk.zooniverse.org/boards/1/discussions
```

For retrieving discussions scoped to a specific project and subject, sorted by most recent comment activity:

```http
GET https://talk.zooniverse.org/discussions?section=project-6789&focus_id=12345&focus_type=Subject&sort=-last_comment_created_at
```

For retrieving all comments in a discussion, sorted by newest first:

```http
GET https://talk.zooniverse.org/discussions/123/comments?sort=-created_at
```

### talkAPI from @zooniverse/panoptes-js

Typically, FEM uses the [talkAPI client](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/lib-panoptes-js/src/talkAPI.js), often with a custom hook.

### talkAPI Custom Hook Examples

The request for discussions scoped to a specific project and subject, through a [talk API discussions hook](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/app-project/src/hooks/useDiscussions.js):

```javascript
const { data: discussions, error, isLoading } = useDiscussions({
  section: 'project-6789',
  focus_id: '12345',
  focus_type: 'Subject',
  sort: '-last_comment_created_at'
})
```

The request for all comments in a discussion, sorted by newest first, through a [talk API comments hook](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/app-project/src/hooks/useComments.js):

```javascript
const { data: comments, error, isLoading } = useComments({
  discussion_id: '123',
  sort: '-created_at'
})
```

The hooks handle client-side authorization with Panoptes auth tokens and provides loading/error state management via SWR.

### Authorization

Certain Talk resources require specific user roles or permissions:

* Moderation endpoints require moderator or admin roles
* Comment, Discussion, and Board creation/editing requires authentication
* Resources may have role-based access controls

### Moderation

Moderation is supported through the Talk API. [additional moderation documentation coming soon]

### Tags

The Talk API supports tags. [additional tags documentation coming soon]

### Examples

Some examples of FEM components that use Talk data include, but are not limited to:

* [Navbar, Notifications and Messages](https://github.com/zooniverse/front-end-monorepo/tree/main/packages/lib-react-components/src/hooks#useunreadmessages)
* [Classify page, QuickTalk](https://github.com/zooniverse/front-end-monorepo/tree/main/packages/lib-classifier/src/components/Classifier/components/QuickTalk)
* FEM Subject Talk Page
  * [Subject discussions](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/app-project/src/screens/SubjectTalkPage/components/SubjectTalkData/SubjectTalkData.jsx)
  * [Subject comments, including hooks useComments, useTalkRoles](https://github.com/zooniverse/front-end-monorepo/blob/main/packages/app-project/src/screens/SubjectTalkPage/components/SubjectTalkData/components/Discussion/Discussion.jsx)

## Contentful

## Zooniverse Blogs
