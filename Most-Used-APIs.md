* This is an outline to be updated *

# APIs used in Zooniverse's frontend

## Panoptes

### Server-side vs Client-side

https://github.com/zooniverse/front-end-monorepo/pull/3345

## ERAS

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


