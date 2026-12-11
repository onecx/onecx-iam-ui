# Coding Standards

All code changes and architectural decisions must strictly adhere to [coding_standards.md](../coding_standards.md).

## Project overview

Angular 20 micro-frontend with **standalone components**, **OnPush change detection** and **signal-first state management**.

Testing framework: **Karma + Jasmine** — do not replace it with Jest and do not add Jest dependencies.

Linting uses the ESLint **flat config** (`eslint.config.mjs`).

## Before changing code

- Read `package.json` and `angular.json` before changing code.
- Follow the existing project style precisely.
- Remove unused imports. Before removing a module import, verify that it is not used in the template or public API.
- After changing a component, check the component, template, spec, harness and every usage of the public API.
- Explain breaking changes before modifying code.
- Use English for comments and documentation.

### Import section order

```text
Angular (@angular/core, @angular/common, @angular/forms, ...)
RxJS interop (@angular/core/rxjs-interop)
RxJS (rxjs, rxjs/operators)
Third-party (primeng/*, ngx-translate/*, file-saver, ...)
OneCX (@onecx/*)
Local (src/app/*)
```

Separate sections with a blank line. Combine imports from the same module and keep them alphabetically ordered.

## Angular 20 patterns

### Components

- Components are standalone; set `standalone: true` explicitly.
- Always use `ChangeDetectionStrategy.OnPush`.
- Use `inject()` for dependency injection instead of constructor parameters.
- Do not add `NgIf`, `NgForOf`, `NgSwitch`, `CommonModule` or `BrowserModule` when a standalone component can use Angular control flow or specific pipes/imports.

### Component API

| Existing decorator | Modern equivalent |
| --- | --- |
| `@Input()` | `input<T>()` / `input.required<T>()` |
| `@Output() EventEmitter` | `output<T>()` |
| `@Input()` + `@Output()` | `model<T>()` / `model.required<T>()` |
| `@ViewChild()` | `viewChild<T>()` |
| `@ViewChildren()` | `viewChildren<T>()` |
| `@ContentChildren()` | `contentChildren<T>()` |

The existing IAM code still uses decorators and constructor state. Match the style of the file being changed until a dedicated API migration is requested.

Remote components and dialog implementations keep decorators when required by `ocxRemoteComponent`, `ocxRemoteWebcomponent` or the OneCX dialog protocol.

### Signals

- Writable state: `public readonly name = signal<T>(initialValue)`.
- Derived state: `public readonly name = computed(() => ...)`.
- `computed()` must be pure: no side effects, no signal writes and no DOM access.
- React to signal changes with `effect()` only for explicit side effects.
- Convert observables to signals with `toSignal()` from `@angular/core/rxjs-interop`.
- Do not migrate the app to zoneless change detection.

### Observables

- Prefer `toSignal()` over `async` pipe for observable-to-template binding when appropriate.
- Use `takeUntilDestroyed(this.destroyRef)` for subscriptions that must be cleaned up.
- Do not use `@UntilDestroy()` or manual `Subscription` variables.
- Use `Subject` plus `switchMap` for cancellable HTTP calls.
- Use `EventEmitter` only for `@Output()` or an external OneCX API contract.

### Templates

- Use `@if`, `@for` and `@switch`; do not add `*ngIf`, `*ngFor` or `*ngSwitch`.
- Extract conditions with more than one operand into named `computed()` signals or named methods.
- Bind signal values directly: `[prop]="mySignal()"`.
- Every interactive element should include an `id`, `[ariaLabel]` and `[pTooltip]` where applicable.
- Use the IAM ID convention: `iam_...`; calculated row IDs use `[id]` bindings.

## Feature structure

- User and role search components live in `src/app/iam/user-search/` and `src/app/iam/role-search/`.
- User details and permissions live in `src/app/iam/user-detail/` and `src/app/iam/user-permissions/`.
- Remote components live in `src/app/remotes/` and implement OneCX remote contracts.
- Feature routes and providers remain in `iam.module.ts`.

## OneCX patterns

- Use `PortalMessageService` for user-visible success, warning and error messages.
- Do not import `ToastModule` or place `<p-toast>` in templates.
- Use `PortalDialogService` for user and role dialogs.
- Use `providePermissionService()` for permission checks and test setup.
- Use `provideTranslateTestingService()` for translation tests.
- Apply the supplied base URL to IAM API configuration in remote components.

## Shared utilities

- Keep shared utility functions in `src/app/shared/utils.ts` inside the `Utils` object so Jasmine can spy on them.
- Do not introduce standalone utility exports for functions that must remain spy-compatible.

## Slot mechanism

- Inject `SlotService` and check whether a slot consumer is registered before rendering a slot.
- Event data returned through `ocx-slot [outputs]` uses `EventEmitter`.
- Subscribe to slot emitters with `takeUntilDestroyed(this.destroyRef)`.

## Remote components

- Components in `src/app/remotes/` implement `ocxRemoteComponent` and `ocxRemoteWebcomponent`.
- Keep `@Input()` for the remote configuration setter required by the web-component contract.
- Apply the supplied base URL to OneCX API configuration and initialize remote configuration consistently.

## Testing with Karma and Jasmine

- 100% coverage is required for statements, branches, functions and lines in new or changed code.
- Use `TestBed.createComponent()`; do not use shallow rendering or `NO_ERRORS_SCHEMA`.
- Do not stub templates with `overrideComponent({ set: { template: '' } })`.
- Set signal inputs with `fixture.componentRef.setInput('name', value)` and trigger change detection with `fixture.detectChanges()`.
- Use `jasmine.createSpyObj<ServiceType>()`, `jasmine.createSpy()` and `spyOn(...).and.callThrough()` as appropriate.
- Reset all spy call counters and reapply default return values in `beforeEach()`.
- Test one behaviour per `it()` block.
- Name tests `should <behaviour> when <condition>`.
- Verify that a public method or signal exists before writing a test for it.
- Use `provideNoopAnimations()` for components that require PrimeNG animations.
- Use real OneCX components in component tests. Use `ONECX_MOCK_COMPONENTS` only when isolation genuinely requires portal component mocks.
- Mock API services with `jasmine.createSpyObj()` or typed provider objects.

For the complete project conventions, component structure and examples, follow [coding_standards.md](../coding_standards.md).
