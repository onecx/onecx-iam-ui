# Coding Standards — onecx-iam-ui

In this project, the main business topics are IAM users and roles.

## Architecture

```text
src/app/
  app.module.ts                         # Root application module
  app.component.ts                      # Root standalone component
  app-entrypoint.component.ts           # Standalone entrypoint
  onecx-iam-remote.module.ts            # Module Federation remote bootstrap
  iam/
    iam.module.ts                       # Feature module and routes
    user-search/                        # User search page
    role-search/                        # Role search page
    user-detail/                        # User details dialog
    user-permissions/                   # User permissions view
  remotes/
    change-password/                    # Change-password remote dialog
    iam-user-roles/                     # User-role slot remote
  shared/
    generated/                          # ⚠️ Auto-generated API layer; do not edit
    label.resolver.ts                   # Route breadcrumb resolver
    utils.ts                            # Shared utilities
    onecx-mock-components.ts            # Test-only OneCX mock components
src/assets/
  api/                                  # OpenAPI definition used by apigen
  i18n/                                 # Translation resources
src/environments/
```

## Generated API layer

The contents of `src/app/shared/generated/` are generated from `src/assets/api/openapi-bff.yaml`. Do not edit generated files directly. Change the API specification or generation configuration, then run `npm run apigen`.

## Code style

The project uses Prettier and ESLint with the flat config in `eslint.config.mjs`.

- Component selectors use the `app-` prefix and kebab-case.
- Directive selectors use the `app` prefix and camelCase.
- Application components are standalone and use `ChangeDetectionStrategy.OnPush`.
- Dependency injection uses `inject()`.
- `@typescript-eslint/no-explicit-any` is disabled, but precise types or narrow interfaces are preferred.
- English is used for comments, documentation and test names.

### Import order

Keep imports in this order:

1. Angular
2. RxJS interop
3. RxJS
4. Third-party packages
5. OneCX packages
6. Local application imports

Separate every section with a blank line. Combine imports from the same module and keep names alphabetically ordered.

## HTML and accessibility

Every interactive element, including `p-button`, `input`, links and controls, must have an `id`, `[ariaLabel]` and `[pTooltip]` where applicable.

IAM element IDs use the `iam_` prefix. Follow the existing structure:

- user search: `iam_user_search_<area>`
- role search: `iam_role_search_<area>`
- user detail: `iam_user_detail_<area>`
- user permissions: `iam_user_permissions_<area>`
- change password: `iam_change_password_<area>`
- calculated row values use `[id]` bindings and must remain unique

```html
<p-button
  id="iam_user_search_action_create"
  [ariaLabel]="'USER.ACTIONS.CREATE' | translate"
  [pTooltip]="'USER.ACTIONS.CREATE' | translate"
  (onClick)="createUser()"
/>
```

Do not hard-code user-visible text. Use i18n keys and the portal translation pipeline.

## Angular patterns

- Use `@if`, `@for` and `@switch` in templates.
- Do not add `NgIf`, `NgForOf`, `NgSwitch`, `CommonModule` or `BrowserModule` when standalone component imports or Angular control flow are sufficient.
- Bind signal values directly, for example `[prop]="visible()"`.
- Convert observables to signals with `toSignal()` where template binding benefits from signals.
- Writable state is `signal<T>(...)` and derived state is `computed(...)`; mark both `readonly`.
- `computed()` must stay pure and must not write signals or access the DOM.
- Use `takeUntilDestroyed(this.destroyRef)` or Angular-native cleanup for subscriptions.
- Single-emission HTTP calls may use `.subscribe()`; cancellable HTTP pipelines use `Subject` plus `switchMap`.
- Use `Subject` for internal event streams. `EventEmitter` is reserved for `@Output()` or an external OneCX API contract.

### Existing API compatibility

The existing IAM code still contains `@Input()`, `@Output()`, `@ViewChild()` and constructor state. Match the style of the file being changed until a dedicated signals migration is requested.

Remote components and OneCX dialog implementations keep decorators when required by `ocxRemoteComponent`, `ocxRemoteWebcomponent` or the OneCX dialog protocol.

## Feature and dialog patterns

- Keep user and role searches in `src/app/iam/user-search/` and `src/app/iam/role-search/`.
- Use `PortalDialogService` for create/edit/change-password and other OneCX dialogs.
- Use `PortalMessageService` for user-visible success, warning and error messages.
- Do not import `ToastModule` or place a toast outlet in application templates.
- Use `providePermissionService()` and OneCX permission checks consistently.

## Shared utilities

Shared utilities live in `src/app/shared/utils.ts`.

```typescript
export const Utils = {
  mapping_error_status(status: number): number {
    return [400, 401, 403, 404, 500].includes(status) ? status : 0
  },

  limitText(text: string | null | undefined, limit: number): string {
    if (!text) return ''
    return text.length < limit ? text : text.substring(0, limit) + '...'
  }
}
```

Keep shared helpers in this object so Jasmine can spy on methods through `jasmine.Spy` or `spyOn(Utils, 'methodName')`.

## Error handling

Use a single `exceptionKey` property for user-visible HTTP errors and map status codes through `Utils.mapping_error_status()`.

```typescript
public exceptionKey: string | undefined = undefined

catchError((err) => {
  this.exceptionKey = 'EXCEPTIONS.HTTP_STATUS_' + Utils.mapping_error_status(err.status) + '.USERS'
  console.error('calledMethodName', err)
  return of([])
})
```

Always log the raw error with `console.error('calledMethodName', err)`.

## Slot mechanism

Inject `SlotService` and check whether a slot consumer is registered before rendering a slot.

```typescript
private readonly slotService = inject(SlotService)
public isUserRolesComponentDefined$ =
  this.slotService.isSomeComponentDefinedForSlot('onecx-user-roles')
```

Subscribe to slot event emitters with `takeUntilDestroyed(this.destroyRef)`.

## Remote components

Components in `src/app/remotes/` implement `ocxRemoteComponent` and `ocxRemoteWebcomponent`.

Keep `@Input()` for the remote configuration setter required by the web-component contract:

```typescript
@Input() set ocxRemoteComponentConfig(config: RemoteComponentConfig) {
  this.ocxInitRemoteComponent(config)
}
```

Apply the supplied base URL to IAM API configuration and initialize remote configuration consistently.

## Testing patterns — Karma and Jasmine

- 100% coverage is required for statements, branches, functions and lines in new or changed code.
- Use `TestBed.createComponent()`; do not use shallow rendering or `NO_ERRORS_SCHEMA`.
- Do not stub templates with `overrideComponent({ set: { template: '' } })`.
- Set signal inputs with `fixture.componentRef.setInput('name', value)` followed by `fixture.detectChanges()`.
- Reset all spy call counters and reapply default return values in `beforeEach()`.
- Use `jasmine.createSpyObj<ServiceType>()` and `jasmine.createSpy()`.
- Use `spyOn(...).and.callThrough()` when the real implementation must also execute.
- Test one behaviour per `it()` block.
- Name tests `should <behaviour> when <condition>`.
- Verify that a public method or signal exists before writing a test for it.
- Use `provideNoopAnimations()` for PrimeNG components that require animations.
- Use `providePermissionService()` and `provideTranslateTestingService()` for OneCX components.

### Standard TestBed setup

```typescript
describe('UserSearchComponent', () => {
  let component: UserSearchComponent
  let fixture: ComponentFixture<UserSearchComponent>

  const adminApiSpy = jasmine.createSpyObj<AdminInternalAPIService>('AdminInternalAPIService', [
    'searchUsersByCriteria',
    'getAllProviders'
  ])

  function initTestComponent(): void {
    fixture = TestBed.createComponent(UserSearchComponent)
    component = fixture.componentInstance
    fixture.detectChanges()
  }

  beforeEach(waitForAsync(() => {
    TestBed.configureTestingModule({
      imports: [UserSearchComponent],
      providers: [
        provideHttpClient(),
        provideHttpClientTesting(),
        provideNoopAnimations(),
        providePermissionService(),
        provideTranslateTestingService({
          de: require('src/assets/i18n/de.json'),
          en: require('src/assets/i18n/en.json')
        }),
        { provide: AdminInternalAPIService, useValue: adminApiSpy }
      ]
    }).compileComponents()
  }))

  beforeEach(() => {
    adminApiSpy.searchUsersByCriteria.calls.reset()
    initTestComponent()
  })

  it('should create the component', () => {
    expect(component).toBeTruthy()
  })
})
```

### Component and mock setup

- Prefer real standalone components and real OneCX modules in TestBed.
- Do not use `NO_ERRORS_SCHEMA` or template stubbing.
- Use `ONECX_MOCK_COMPONENTS` only when a real portal component cannot be initialized in isolation.
- Reset `jasmine.createSpyObj()` call counters and set default return values in `beforeEach()`.
- Mock API services with `jasmine.createSpyObj()` or a typed provider object.
- Mock the router with `jasmine.createSpyObj<Router>()` and a typed provider override.

## Component harnesses

Use CDK component harnesses for complex components when available. Search for `*.harness.ts` and use `TestbedHarnessEnvironment.harnessForFixture()` before adding direct DOM queries.
