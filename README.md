# Tripo 3D for n8n

Create a 3D asset from text or reference views, convert a model, or rig and animate it in n8n using Ace Data Cloud.

## Installation

In self-hosted n8n, open **Settings → Community nodes → Install**, enter `@acedatacloud/n8n-nodes-tripo`, then add **Tripo 3D** to a workflow.

## Credentials

Sign in to [Applications](https://platform.acedata.cloud/console/applications) and find **General Application**. If no key is shown, select **Create API Key**. Click the copy button to the right of **API KEY**.

![Copy the API key from General Application](https://cdn.acedata.cloud/dvc3cg.jpg)

Confirm the key can access [Tripo 3D](https://platform.acedata.cloud/documents/tripo). In n8n, paste the raw key into **API Token** in the **Tripo 3D API** credential. The credential test queries a placeholder task ID.

## Use the node

| Resource | Operations |
| --- | --- |
| Generation | Generate from a text prompt, one image URL, or multiple views. For multiple views, provide front, left, back and right images in order. Use `null` to skip a view. |
| Model | Import a public HTTPS model URL, texture a model, or convert to GLTF, FBX, USDZ, OBJ, STL or 3MF. |
| Animation | Check rigging suitability, rig a model, or retarget one to five animation presets onto a rigged model. |
| Task | Get a task by ID or trace ID. Get Many accepts up to 100 task IDs or trace IDs. |

Each submission sends one asynchronous request per input item and returns the API's `task_id`. Set an optional HTTPS callback URL or poll **Task → Get** with that ID. A task is complete when `response.success` is a boolean. On success, use `response.data` for model download URLs, optional preview images, or rig-check results. A failed task contains `response.error`. Get Many keeps the original response with ordered `items`, including `null` for missing records, and `count`. Prices and available models are listed on the [Tripo service page](https://platform.acedata.cloud/documents/tripo).

Import [Recover Tripo jobs by Ace Trace ID](examples/recover-tripo-jobs-by-trace.json) if you kept a request’s Ace Trace ID and need to recover the original job. The inactive template removes duplicate trace IDs and sends one **Task → Get Many** request. Replace the sample IDs with your own existing Trace IDs and select your Tripo credential. The response preserves input order and returns `null` for missing records. The workflow performs a task lookup without creating a new model.

Import [Query existing task](examples/query-existing-task.json) to retrieve a result. [Generate and wait](examples/generate-and-wait.json) submits one billable generation per input item and polls that task for up to 30 minutes. Select your credential on each Tripo node before running a workflow.

## Development

Run `pnpm install --frozen-lockfile`, `pnpm run build`, `pnpm run lint`, and `pnpm test`. Run `bash scripts/smoke-docker.sh` to install the packed node into n8n and exercise a credential-free lookup.
