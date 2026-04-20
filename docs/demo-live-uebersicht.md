# ReelPeel: Demo / Live Uebersicht

## Aktueller Stand

- Die Browser-Extension nutzt aktuell `POST /json`.
- `/json` liefert immer eine feste Demo-Antwort.
- Die echte Verarbeitung laeuft ueber `POST /process`.
- `POST /evidence_summary` ist bereits live.

## Modi

| Modus | Endpoint | Effekt | Aktive Pipeline |
| --- | --- | --- | --- |
| Demo | `/json` | feste Beispielantwort, keine echte Analyse | keine |
| Live | `/process` mit `mock=false` | Reel-URL wird heruntergeladen und live verarbeitet | `VIDEO_URL_PIPELINE_CONFIG` |
| Mock | `/process` mit `mock=true` | lokales `<reel_id>.wav` wird verarbeitet | `AUDIO_PIPELINE_CONFIG` |

## Umstellen

### Demo -> Live

In `browser-extension/background.js`:

```js
fetch(`${API_BASE}/json`, {
```

auf:

```js
fetch(`${API_BASE}/process`, {
```

lassen. Der aktuelle Extension-Request sendet effektiv `mock=false`, also startet dann die Live-Video-Pipeline.

### Demo -> Mock

Ebenfalls auf `/process` umstellen und im Request `mock: true` senden.

## Aktive Pipeline je Modus

### 1. Demo (`/json`)

- keine Pipeline
- nur feste JSON-Antwort

### 2. Live (`/process`, `mock=false`)

1. `download_reel`
2. `video_to_audio`
3. `audio_to_transcript`
4. `extraction`
5. `generate_query`
6. `fetch_links`
7. `abstract_evidence`
8. `weight_evidence`
9. `rerank_evidence`
10. `stance_evidence`
11. `truthness`
12. `scoring`

### Modelle in Live

| Schritt | Modell |
| --- | --- |
| `download_reel` | kein Modell |
| `video_to_audio` | kein Modell |
| `audio_to_transcript` | `tiny.en` |
| `extraction` | `gemma3:27b` |
| `generate_query` | `gemma3:12b` |
| `fetch_links` | kein Modell |
| `abstract_evidence` | kein Modell |
| `weight_evidence` | kein Modell |
| `rerank_evidence` | `BAAI/bge-reranker-v2-m3` |
| `stance_evidence` | `cnut1648/biolinkbert-mednli` |
| `truthness` | `gemma3:27b` |
| `scoring` | kein Modell |

### 3. Mock (`/process`, `mock=true`)

1. `audio_to_transcript`
2. `extraction`
3. `generate_query`
4. `fetch_links`
5. `abstract_evidence`
6. `weight_evidence`
7. `truthness`
8. `scoring`

### Modelle in Mock

| Schritt | Modell |
| --- | --- |
| `audio_to_transcript` | `large-v3` |
| `extraction` | `gemma3:12b` |
| `generate_query` | `gemma3:12b` |
| `fetch_links` | kein Modell |
| `abstract_evidence` | kein Modell |
| `weight_evidence` | kein Modell |
| `truthness` | `gemma3:12b` |
| `scoring` | kein Modell |
