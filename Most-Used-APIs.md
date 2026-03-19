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

### Basic GET Examples

For project-scoped user classifications, bucketed by day:

```http
GET https://eras.zooniverse.org/classifications/users/12345?project_id=6789&period=day
```

For a bounded 7-day window:

```http
GET https://eras.zooniverse.org/classifications/users/12345?project_id=6789&period=day&start_date=2023-05-01&end_date=2023-05-08
```

### Equivalent Hook Example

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

### Response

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

## Talk

## Contentful

## Zooniverse Blogs


