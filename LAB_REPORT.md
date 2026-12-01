# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: https://github.com/Lo-13/AI53_Phase2_Lab.git
- Expected model version: `phase1-reference-v1` 
- Three class labels: `angular_leaf_spot`, `bean_rust`, `healthy` 

- First pushed commit SHA: faa29f657fd68b1371bb3ff0172f124a00883c77


### Question 1 · Explanation (What does the model version identify? What does the Git SHA you just recorded identify?)

Answer: The model version identify which model is train and the git SHA give acces to a save to a certain time of the code.

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1: {
  "label": "angular_leaf_spot",
  "confidence": 0.5016346573829651,
  "model_version": "phase1-reference-v1"
}

- Browser prediction JSON for `data/current/leaf-01.jpg` (`UNAVAILABLE` and the error shown if the page gives no prediction):

### Question 2 · Explanation

Answer:
- `/health` returns the current status of the application
- `/ready` the model was loaded successfully

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch: main
- Local commit SHA: b36d512716ecbbcef4bb4c8b7cf41ea9be48844a
- Local API test count: 7 passed in 1.42s
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`): main
- Actions run URL: https://github.com/Lo-13/AI53_Phase2_Lab/actions/runs/46650646943
- `tests` job status: PASS
- `docker-build` job status: PASS 
- Container smoke result or first failed CI step: PASS GET /ready (model_version=phase1-reference-v1)
PASS GET /health
PASS POST /predict (label=angular_leaf_spot, model_version=phase1-reference-v1)
{
  "label": "angular_leaf_spot",
  "confidence": 0.5016347169876099,
  "model_version": "phase1-reference-v1"
}

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer: all the tests need to be done before we merge

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`): LOCAL
- Target URL: http://127.0.0.1:8000
- Tested commit SHA: b36d512716ecbbcef4bb4c8b7cf41ea9be48844a
- Expected model version from Checkpoint 1: phase1-reference-v1
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none):
- Smoke check result (`PASS` or `FAIL`): PASS
- First error, if any:
- Earlier Render attempt, if switching to local (URL if available and reason for switching): I don't find the Render so i didn't make it 

### Question 4 · Explanation

Answer: /health 200 = service running and with an unexpeted model the test is useless so we can not make this running, we can not trust the answer

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | 0.4724440528104574| 0.47574189751633994| K-S p_value| 0.8079631540901643| 0.05| NO DRIFT|
| `SHIFTED` | 0.4724440528104574| 0.16466240836601304| K-S p_value| 1.6911233892144742e-17| 0.05| DRIFT|


- Final full test count:9 passed, 10 warnings in 8.09s

### Question 5 · Explanation (Use the p-values and threshold to explain both drift results. What real change could cause the brightness shift? Why are labels needed to check accuracy?)

Answer: in CURRENT the value is above the threshold (0.8>0.05) so there is not DRIFT but for the SHIFTED the value is under so there is a DRIFT (1.67e-17<0.05)  
The actual light (time of the journey) where the photo is taken (interior, exterior) the meteo or also because of the camera
Labels are needed because the accuracy only show if the picture change not if it is correct
