<div align="center">

# TaskFlow

**Interactive showcase of an Angular 17 task manager: architecture, code and a live UI preview on one page.**

[![Live demo](https://img.shields.io/badge/Live_demo-za1ten.github.io%2Ftaskflow-7c6aff?style=for-the-badge)](https://za1ten.github.io/taskflow/)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular_17-DD0031?style=flat-square&logo=angular&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-B7178C?style=flat-square&logo=reactivex&logoColor=white)
![NgRx](https://img.shields.io/badge/NgRx-BA2BD2?style=flat-square&logo=ngrx&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)

<img src="docs/preview.png" alt="TaskFlow: live UI preview tab" width="860">

</div>

## What's inside

One self-contained `index.html` with eight tabs:

| Tab | What it shows |
|---|---|
| **Overview** | Project structure and the data flow: Component → Action → Effect → Service → Reducer → Selector → Template |
| **Live Demo** | Clickable UI preview: add tasks, filter All / Active / Done, priorities and labels |
| **Models + State** | TypeScript interfaces for tasks, users, filters and WebSocket events |
| **Components** | Smart / dumb split: `TaskList` container, `TaskItem` and `TaskForm` presentational, `OnPush` |
| **Services** | `HttpClient` + `WebSocketSubject` with auto-reconnect, `switchMap` / `retryWhen` / `shareReplay` |
| **NgRx Store** | Actions, reducer, selectors (`createSelector`), effects |
| **Signals** | `signal()`, `computed()`, `toSignal()` for local UI state without NgRx overhead |
| **Tests** | Jest + TestBed: reducer, service with `HttpTestingController`, component |

## Tech stack

- **TypeScript**: strict types, interfaces, generics
- **Angular 17**: standalone components, `OnPush` change detection, `inject()`
- **RxJS**: `switchMap`, `mergeMap`, `concatMap`, `retryWhen`, `shareReplay`
- **NgRx**: actions, reducers, selectors, effects
- **Signals**: `signal()`, `computed()`, `toSignal()`
- **WebSocket**: `WebSocketSubject` with auto-reconnect
- **Testing**: Jest + TestBed, `HttpTestingController`

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
